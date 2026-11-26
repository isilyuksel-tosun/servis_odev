# RectangleArea ROS 2 Servis Ödevi

## Derleme ve Çalıştırma Komutları

### 1. Paketleri Derleme
```bash
cd ~/ros2_ws
colcon build --packages-select alan_interfaces alan_py
source install/setup.bash
```

### 2. Sunucuyu Başlatma
```bash
ros2 run alan_py alan_sunucu
```

### 3. İstemci ile Test (Pozitif ve Negatif Değerler)
```bash
ros2 run alan_py alan_istemci 5.0 4.0
ros2 run alan_py alan_istemci -3.0 4.0
```

### 4. `ros2 service call` Doğrulaması ve Çıktısı
Komut:
```bash
ros2 service call /rectangle_area alan_interfaces/srv/RectangleArea "{width: 6.0, height: 3.5}"
```
Çıktı:
```text
requester: making request: alan_interfaces.srv.RectangleArea_Request(width=6.0, height=3.5)

response:
alan_interfaces.srv.RectangleArea_Response(area=21.0, success=True)
```

## Terminal Ekran Görüntüleri

### Sunucu Çıktısı
![Sunucu Çıktısı](sunucu_ekran_goruntusu.png)

### İstemci ve `ros2 service call` Çıktısı
![İstemci Çıktısı](istemci_ekran_goruntusu.png)
