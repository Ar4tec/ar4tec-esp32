# AR4TEC — ESP32 smart home projects

Files for the AR4TEC episode about the ESP32 (Bluetooth Proxy + LD2410C presence radar).
ملفات حلقة AR4TEC عن الـ ESP32: بلوتوث بروكسي، وحساس وجود بالرادار LD2410C.

---

## المشروع الأول: Bluetooth Proxy (بدون ولا سطر كود)

1. وصّل لوحة الـ ESP32 بالكمبيوتر بكبل USB-C بينقل بيانات (مش كبل شحن بس).
2. افتح https://esphome.io/projects/ من Chrome أو Edge على الكمبيوتر.
3. اختار **Bluetooth Proxy**، وبعدين **Generic ESP32**، واضغط **Connect**.
4. اختار منفذ اللوحة (عندي كان CP2102)، وبعدين **Install**.
5. حط اسم شبكة الواي فاي وكلمة السر، وبعدين ضيف الجهاز من الإشعار يلي بيطلع بـ Home Assistant.
6. افصلها من الكمبيوتر، وحطها على شاحن عادي **قريب من الجهاز البلوتوث** يلي عنده مشكلة. المكان هو القصة كلها.

## المشروع التاني: حساس وجود ESP32 + LD2410C

### التوصيل

| LD2410C | ESP32 |
|---|---|
| VCC | VIN (5V) |
| GND | GND |
| TX | RX2 (GPIO16) |
| RX | TX2 (GPIO17) |

البريد بورد اختياري، وفيك توصل بأسلاك جمبر أنثى ↔ أنثى مباشرة.

### أسرع طريقة: ملف جاهز (.bin) بدون ما تكتب شي

1. حمّل الملف `ar4tec-presence-firmware.factory.bin` من هالصفحة.
2. افتح https://web.esphome.io من Chrome أو Edge على الكمبيوتر، ووصّل اللوحة بكبل USB.
3. اضغط **Connect** واختار اللوحة، وبعدين **Install** واختار الملف يلي حمّلته.
4. بعد ما يخلص، اضغط **Connect** مرة تانية وحط اسم الواي فاي وكلمة السر (أو اتصل من الموبايل بشبكة `AR4TEC-Presence-Setup`).
5. Home Assistant بيكتشفها لحاله. وإذا ما عندك Home Assistant، افتح عنوان اللوحة من المتصفح.

الملف الجاهز ما فيه أي كلمة سر. إذا بدك تشفّر الاتصال وتحط كلمة سر لصفحة الويب، استعمل ملف `ar4tec-presence.yaml` من الطريقة التانية.

### الطريقة التانية: من ESPHome Device Builder

1. انسخ `secrets.example.yaml` لملف اسمه `secrets.yaml`، وحط فيه معلوماتك.
2. من Home Assistant افتح **ESPHome Device Builder**، واعمل جهاز جديد، والصق محتوى `ar4tec-presence.yaml`.
3. أول مرة ثبّته بكبل USB، وبعدها التحديثات بتصير عالواي فاي.
4. الضو الأزرق عاللوحة بيضل شغّال طول ما في حدا بالغرفة.
5. مدة الانتظار قبل ما يعتبر الغرفة فاضية مخزّنة بالحساس نفسه، وفيك تغيّرها من تطبيق HLKRadar عالموبايل (الـ LD2410C فيه بلوتوث).

**بدون Home Assistant:** افتح عنوان اللوحة من المتصفح على شبكة البيت، وبتلاقي صفحة فيها قراءات الحساس ومحمية بكلمة سر.

### الأمان
- ما تشارك ملف `secrets.yaml` مع حدا.
- خلّي اتصال Home Assistant مشفّر بالمفتاح، وحدّث ESPHome باستمرار.

---

## English (short)

**Bluetooth Proxy:** open https://esphome.io/projects/ in Chrome or Edge on a desktop → Bluetooth Proxy → Generic ESP32 → Connect → Install → add your Wi-Fi → adopt it in Home Assistant. Place it close to the Bluetooth device.

**Presence sensor (ESP32 + LD2410C):** quickest way: download `ar4tec-presence-firmware.factory.bin`, open https://web.esphome.io in Chrome/Edge, Connect → Install → pick the file, then set your Wi-Fi. Or build it yourself: wire VCC→VIN (5V), GND→GND, TX→GPIO16 (RX2), RX→GPIO17 (TX2). Copy `secrets.example.yaml` to `secrets.yaml`, fill it in, paste `ar4tec-presence.yaml` into ESPHome Device Builder and install over USB the first time. The blue on-board LED stays on while someone is in the room.

Docs: https://esphome.io/components/sensor/ld2410/

YouTube: https://youtube.com/@ar4tec
