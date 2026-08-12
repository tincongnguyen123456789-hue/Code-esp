#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <WiFi.h>
#include <time.h>
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>

// ---------------- CẤU HÌNH PHẦN CỨNG & WIFI ----------------
#define SDA_PIN 8
#define SCL_PIN 9
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

const char* ssid     = "TEN_WIFI_2.4G_CUA_BAN";
const char* password = "MAT_KHAU_WIFI";

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// ---------------- CẤU HÌNH BLUETOOTH BLE ----------------
#define SERVICE_UUID           "6E400001-B5A3-F393-E0A9-E50E24DCCA9E"
#define CHARACTERISTIC_UUID_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"

String bleMessage = "Chua co tin nhan";
bool hasNewBLEMsg = false;
int currentMode = 1; // 1: NTP Clock, 2: Graphics, 3: Animation, 4: BLE Message
unsigned long lastModeSwitch = 0;

// ---------------- DỮ LIỆU FRAME KHUNG HÌNH VIDEO/HOẠT HÌNH ----------------
const unsigned char frame_0[] PROGMEM = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xc0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x0f, 0xf0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00
};

const unsigned char frame_1[] PROGMEM = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x07, 0xe0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x1f, 0xf8, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00
};

const unsigned char* const animFrames[] PROGMEM = { frame_0, frame_1 };
const int TOTAL_ANIM_FRAMES = sizeof(animFrames) / sizeof(animFrames[0]);

// ---------------- CÁC HÀM XỬ LÝ BLUETOOTH ----------------
class MyCallbacks: public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pCharacteristic) {
      std::string rxValue = pCharacteristic->getValue();
      if (rxValue.length() > 0) {
        bleMessage = "";
        for (int i = 0; i < rxValue.length(); i++) {
          bleMessage += rxValue[i];
        }
        
        // Điều hướng chế độ nếu gửi lệnh '1', '2', '3', '4' từ điện thoại
        if (bleMessage == "1") currentMode = 1;
        else if (bleMessage == "2") currentMode = 2;
        else if (bleMessage == "3") currentMode = 3;
        else {
          currentMode = 4; // Chuyển sang màn hình hiển thị tin nhắn vừa gửi
        }
        hasNewBLEMsg = true;
      }
    }
};

// ---------------- HÀM VẼ CÁC CHẾ ĐỘ HIỂN THỊ ----------------

// Chế độ 1: Đồng hồ Wi-Fi NTP + Icon Đồ họa
void renderClockScreen() {
  struct tm timeinfo;
  display.clearDisplay();
  
  // Vẽ Icon Pin góc trên bên phải
  display.drawRect(108, 2, 16, 8, SSD1306_WHITE);
  display.fillRect(124, 4, 2, 4, SSD1306_WHITE);
  display.fillRect(110, 4, 10, 4, SSD1306_WHITE);
  
  // Vẽ Tiêu đề & Trạng thái WiFi
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 2);
  display.print("WiFi: OK");

  if (getLocalTime(&timeinfo)) {
    // Ngày tháng
    display.setCursor(30, 20);
    display.printf("%02d/%02d/%04d", timeinfo.tm_mday, timeinfo.tm_mon + 1, timeinfo.tm_year + 1900);
    
    // Giờ phút giây
    display.setTextSize(2);
    display.setCursor(16, 40);
    display.printf("%02d:%02d:%02d", timeinfo.tm_hour, timeinfo.tm_min, timeinfo.tm_sec);
  } else {
    display.setCursor(20, 30);
    display.print("Dang dong bo...");
  }
  display.display();
}

// Chế độ 2: Trình diễn các nét vẽ đồ họa (Graphics Demo)
void renderGraphicsScreen() {
  display.clearDisplay();
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("== GRAPHICS DEMO ==");
  
  // Các đường vẽ & hình khối
  display.drawLine(0, 12, 127, 12, SSD1306_WHITE);
  display.drawRect(5, 20, 30, 20, SSD1306_WHITE);
  display.fillRect(42, 20, 30, 20, SSD1306_WHITE);
  display.drawCircle(90, 30, 10, SSD1306_WHITE);
  display.drawTriangle(10, 60, 40, 60, 25, 45, SSD1306_WHITE);
  display.drawRoundRect(55, 45, 65, 15, 4, SSD1306_WHITE);
  
  display.display();
}

// Chế độ 3: Phát Hoạt hình / Video Bitmap
void renderAnimationScreen() {
  for (int i = 0; i < TOTAL_ANIM_FRAMES; i++) {
    display.clearDisplay();
    display.drawBitmap(0, 0, animFrames[i], SCREEN_WIDTH, SCREEN_HEIGHT, SSD1306_WHITE);
    display.display();
    delay(100); // 10 FPS
  }
}

// Chế độ 4: Hiển thị Tin nhắn nhận qua Bluetooth BLE
void renderBLEScreen() {
  display.clearDisplay();
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("== BLE MESSAGE ==");
  display.drawFastHLine(0, 10, 128, SSD1306_WHITE);
  
  display.setCursor(0, 20);
  display.println(bleMessage);
  display.display();
}

// ---------------- SETUP & MAIN LOOP ----------------
void setup() {
  Wire.begin(SDA_PIN, SCL_PIN);
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  
  // Màn hình khởi động
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(15, 20);
  display.print("ESP32-C3 ALL-IN-1");
  display.setCursor(10, 40);
  display.print("Connecting WiFi...");
  display.display();

  // Kết nối Wi-Fi
  WiFi.begin(ssid, password);
  int timeout = 0;
  while (WiFi.status() != WL_CONNECTED && timeout < 20) {
    delay(500);
    timeout++;
  }
  
  // Cấu hình giờ NTP Việt Nam (UTC+7)
  configTime(25200, 0, "pool.ntp.org", "time.nist.gov");

  // Khởi tạo Bluetooth BLE
  BLEDevice::init("ESP32C3_ALL_IN_1");
  BLEServer *pServer = BLEDevice::createServer();
  BLEService *pService = pServer->createService(SERVICE_UUID);
  BLECharacteristic *pRxCharacteristic = pService->createCharacteristic(
                                           CHARACTERISTIC_UUID_RX,
                                           BLECharacteristic::PROPERTY_WRITE
                                         );
  pRxCharacteristic->setCallbacks(new MyCallbacks());
  pService->start();
  
  BLEAdvertising *pAdvertising = BLEDevice::getAdvertising();
  pAdvertising->addServiceUUID(SERVICE_UUID);
  pAdvertising->start();

  lastModeSwitch = millis();
}

void loop() {
  // Tự động xoay vòng Chế độ 1 -> 2 -> 3 mỗi 6 giây (Nếu không có tin nhắn BLE mới)
  if (!hasNewBLEMsg && (millis() - lastModeSwitch > 6000)) {
    lastModeSwitch = millis();
    currentMode++;
    if (currentMode > 3) currentMode = 1; // Lặp lại từ chế độ 1
  }

  // Thực thi chế độ tương ứng
  switch (currentMode) {
    case 1:
      renderClockScreen();
      delay(1000);
      break;
    case 2:
      renderGraphicsScreen();
      delay(500);
      break;
    case 3:
      renderAnimationScreen();
      break;
    case 4:
      renderBLEScreen();
      delay(500);
      break;
  }
}
