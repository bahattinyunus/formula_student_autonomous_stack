# Formula Student Autonomous Stack 🏎️🤖

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![ROS2](https://img.shields.io/badge/ROS2-Humble-green)
![License](https://img.shields.io/badge/license-MIT-brightgreen)
![Status](https://img.shields.io/badge/status-In%20Development-orange)

> **Formula Student Otonom Yarışları için geliştirilmiş, yüksek performanslı, modüler ve ölçeklenebilir ROS2 tabanlı otonom sürüş yığını.**

---

## 📖 Hakkında: Vizyon ve Otonom Mühendislik Felsefesi

Bu proje, modern otomotiv endüstrisinin en zorlu disiplinlerinden biri olan otonom sürüş teknolojilerini, Formula Student (FS) otonom kategori yarışlarının (FSG, FS East, FS Turkey) dinamik ve katı kuralları çerçevesinde ele alan bir **mühendislik manifestosu**dur. Sadece bir yazılım paketi değil, aynı zamanda otonom bir aracın donanım-yazılım senkronizasyonunu, gerçek zamanlı veri işleme kapasitesini ve kritik karar verme mekanizmalarını optimize eden entegre bir ekosistemdir.

**"Yarışarak Öğrenme" (Learning by Racing)** felsefesini temel alan bu stack, teorik algoritmaların pratik pist koşullarında (değişken ışıklandırma, farklı zemin sürtünmeleri, yüksek hızlar) nasıl "hayatta kalabileceğini" kanıtlamak için tasarlanmıştır. Geliştirme sürecinde ROS2 Humble'ın sunduğu düşük gecikmeli (low-latency) iletişim mimarisi, modülerlik ve deterministik çalışma prensipleri rehber edinilmiştir. Bu sayede, sistem hem bir simülasyon ortamında (Gazebo/SVL) hem de gerçek bir FS aracının üzerinde aynı kararlılıkla çalışabilmektedir.

---

## 🏗️ Teknik Mimari: ROS2 Tabanlı Otonom Ekosistem

Sistem mimarimiz, her biri birer otonom yetkinlik dikeyini temsil eden ROS2 düğümlerinden (nodes) oluşan dağıtık bir yapı üzerine kurgulanmıştır. Bu modülerlik, sistemin bir parçasında yapılan optimizasyonun (örneğin kontrolcüdeki bir güncellemenin) diğer modülleri (algılama veya planlama) etkilemeden bağımsız olarak test edilmesine olanak tanır.

```mermaid
graph TD
    subgraph "Sensing Layer (Physical & Virtual)"
        LiDAR["💎 3D LiDAR (Point Cloud Data)"]
        Cam["📸 Dual Camera Setup (Visual Odometry)"]
        IMU["🌀 9-Axis IMU & Dual-Antenna GNSS"]
        Odom["⚙️ Wheel Speed Sensors (TCP/IP)"]
    end

    subgraph "Perception: Understanding the World"
        CD["🎯 Cone Detection (DL & Geometric)"]
        Seg["🧹 Ground Segmentation (RANSAC/Filtering)"]
        Fusion["🤝 Semantic Sensor Fusion (EKF-based)"]
    end

    subgraph "SLAM & Localization: Where am I?"
        Mapping["🗺️ SLAM Engine (FastSLAM / Graph-Based)"]
        Loc["📍 High-Precision Localization"]
    end

    subgraph "Planning: Strategy & Trajectory"
        GlobalPlan["🚀 Centerline & Track Geometry"]
        LocalPlan["🏎️ Velocity Profiling & Path Optimization"]
    end

    subgraph "Control: Action & Execution"
        MPC["🎮 Model Predictive Control (Dynamic Model)"]
        LowLevel["⚡ Steer/Drive Controller (CAN Bus)"]
    end

    LiDAR --> Seg
    Cam --> CD
    Seg --> CD
    IMU --> Fusion
    Odom --> Fusion
    CD --> Mapping
    Fusion --> Mapping
    Mapping --> Loc
    Loc --> GlobalPlan
    GlobalPlan --> LocalPlan
    LocalPlan --> MPC
    MPC --> LowLevel
```

### Modül Bazlı Teknik Derinlik

#### 1. Perception: Semantik Çevre Anlama 📷
*   **Deep Learning Based Cone Detection:** Sistem, pist sınırlarını belirleyen mavi, sarı ve turuncu konileri tespit etmek için özelleştirilmiş **YOLOv8** mimarisini kullanır. Bu model, düşük ışık ve yüksek hızlı hareketlerdeki "motion blur" etkisine karşı eğitilerek 30+ FPS hızında çıkarım (inference) yapabilmektedir.
*   **LiDAR Point Cloud Segmentation:** 3D LiDAR verileri, zemin parçalama (ground removal) için **RANSAC** tabanlı algoritmalarla işlenir. Pist yüzeyi ve koni nesneleri birbirinden ayrıştırıldıktan sonra, Öklid Kümeleme (Euclidean Clustering) yöntemiyle konilerin 3D koordinatları (x, y, z) milimetrik hassasiyetle hesaplanır.
*   **Multi-Sensor Fusion:** Kamera verileriyle LiDAR verileri **Early Fusion** veya **Late Fusion** yaklaşımlarıyla birleştirilir. Bu, kör noktaların minimize edilmesini ve hatalı pozitiflerin (false positives) elenmesini sağlayarak güvenilir bir "semantic map" oluşturur.

#### 2. SLAM: Dinamik Ortamda Konumlandırma 🗺️
*   **FastSLAM & Graph-Based SLAM:** Araç, daha önce bilmediği bir pistte ilerlerken, koni koordinatlarını "landmark" olarak kullanarak eş zamanlı haritalama yapar. **Pose Graph Optimization** teknikleri sayesinde, "loop closure" (tur tamamlama) anında biriken sürüklenme hataları (drift errors) otomatik olarak düzeltilir.
*   **Robust State Estimation:** Aracın anlık durumu (pozisyon, yönelim, hız), **Extended Kalman Filter (EKF)** veya **Unscented Kalman Filter (UKF)** kullanılarak IMU, Wheel Encoder ve LiDAR odomatrisi verilerinin füzyonu ile tahmin edilir. Bu, yer işaretlerinin (landmarks) eksik olduğu tünel veya düzlük bölümlerinde bile konum hassasiyetini korur.

#### 3. Planning: Optimal Yarış Stratejisi 🛣️
*   **Delaunay Triangulation & Voronoi Diagrams:** Algılanan koni çiftleri (sağ ve sol) arasında dinamik bir üçgenleme yapılarak pistin orta hattı (centerline) hesaplanır. Bu, aracın güvenli bir koridorda kalmasını garanti eder.
*   **Trajectory Optimization & Curvature Calculation:** Yarış çizgisini (racing line) optimize etmek için spline interpolasyonları ve kavis (curvature) analizleri yapılır. Amaç, merkezkaç kuvvetini minimize ederek en yüksek viraj çıkış hızını elde etmektir.
*   **Velocity Profiling:** Aracın fiziksel limitlerini (lastiğin tutunma kapasitesi, motor tork eğrisi) dikkate alan, virajlardan önce frenleme ve viraj çıkışında maksimum ivmelenme stratejisi güden deterministik bir hız profili çıkarılır.

#### 4. Control: Dinamiklerin Yönetimi ve İcra 🎮
*   **Model Predictive Control (MPC):** Aracın lineer olmayan dinamik modelini (Non-linear Bicycle Model) kullanarak belirli bir zaman ufku (horizon) için en uygun kontrol girdilerini hesaplar. MPC, yol takibinde PID'ye göre çok daha stabil ve öngörülü bir performans sunarak yüksek hızlarda savrulmayı önler.
*   **Lateral & Longitudinal Control:** Direksiyon açısı (lateral) ve ivmelenme/frenleme (longitudinal) komutları, birbirleriyle haberleşerek aracın "understeer" veya "oversteer" durumlarına girmesini dinamik olarak engeller. Komutlar, milisaniyelik gecikmelerle CAN hatı üzerinden araç ECU'suna aktarılır.

---

## 🚀 Kurulum ve Kullanım

### Gereksinimler
*   **Ubuntu 22.04 LTS**
*   **ROS2 Humble Hawksbill**
*   **Python 3.10+ & C++17**

### Adım Adım Kurulum

1.  **Repoyu Klonlayın:**
    ```bash
    git clone https://github.com/bahattinyunus/formula_student_autonomous_stack.git
    cd formula_student_autonomous_stack
    ```

2.  **Bağımlılıkları Yükleyin:**
    ```bash
    rosdep install --from-paths src --ignore-src -r -y
    ```

3.  **Projeyi Derleyin:**
    ```bash
    colcon build --symlink-install
    source install/setup.bash
    ```

4.  **Simülasyonu Başlatın (Örnek):**
    ```bash
    ros2 launch simulation gazebo_track.launch.py
    ```

---

## 📂 Proje Yapısı

```text
formula_student_autonomous_stack/
├── docs/                 # Teknik dokümantasyon ve raporlar
├── scripts/              # Yardımcı araçlar ve setup scriptleri
├── src/
│   ├── perception/       # Algılama algoritmaları (LiDAR, Kamera)
│   ├── slam/             # Haritalama ve konumlandırma
│   ├── planning/         # Rota planlama ve optimizasyon
│   ├── control/          # MPC ve kontrolcü kodları
│   ├── simulation/       # Gazebo dünyaları ve araç modelleri
│   └── vehicle_interface/# CAN bus ve sensör sürücüleri
├── LICENSE
├── README.md
└── ...
```

---

## 🧑‍💻 Geliştirici Bilgileri ve Vizyon

Bu proje, otonom sistemler ve yapay zeka alanında Türkiye'nin teknolojik bağımsızlığına katkıda bulunmayı hedefleyen vizyoner bir bakış açısıyla geliştirilmektedir.

**Bahattin Yunus Çetin**
*   **Ünvan:** IT Architect
*   **Eğitim:** Üniversite Öğrencisi (Of, Trabzon) - Akademik disiplin ile sahada uygulama becerisini harmanlıyor.
*   **Odak Alanları:** Otonom Araçlar, Robotik Sistem Mimarileri, Gerçek Zamanlı Veri İşleme ve Dağıtık Sistemler.
*   **Hedef:** Milli Teknoloji Hamlesi ruhuyla, Formula Student gibi global arenalarda yerli otonom yazılım çözümlerinin yetkinliğini kanıtlamak ve bu alandaki bilgi birikimini açık kaynak topluluklarına sunarak kolektif bir kalkınma modeline destek olmak.

**İletişim & Network:**
*   **GitHub:** [@bahattinyunus](https://github.com/bahattinyunus) - Proje güncellemeleri ve teknik çalışmalar için takip edebilirsiniz.
*   **LinkedIn:** [linkedin.com/in/bahattinyunus](https://www.linkedin.com/in/bahattinyunus/) - Profesyonel işbirlikleri ve networking için iletişime geçebilirsiniz.

---

## 🤝 Katkıda Bulunma: Geleceği Birlikte İnşa Edelim

Otonom sürüş, tek bir dâhinin değil, tutkulu bir topluluğun ortak başarısıdır. Bu projenin bir parçası olmak, algoritmalarınızı gerçek bir yarış aracının kalbinde test etmek demektir.

1.  **Fikir Alışverişi:** Yeni bir algoritma öneriniz mi var? [Discussion](https://github.com/bahattinyunus/formula_student_autonomous_stack/issues) açarak bize katılın.
2.  **Kodu Geliştirme:** Fork'layın, branch açın (`feature/NewAlgo`) ve en iyi optimizasyonlarınızı PR olarak gönderin.
3.  **Dokümantasyon:** Teknik detayları daha anlaşılır kılmak için rehberleri güncelleyin.

Proje, açık kaynak felsefesine sıkı sıkıya bağlıdır. `CONTRIBUTING.md` dosyasını okuyarak hemen başlayabilirsiniz.

---

## 📄 Lisans ve Etik Kullanım

Bu proje **MIT Lisansı** altında sunulmaktadır. Bu, yazılımın özgürce kullanılabileceği, kopyalanabileceği ve değiştirilebileceği anlamına gelir; ancak akademik çalışmalarda veya ticari türevlerde kaynak gösterilmesi topluluk etiği açısından beklenmektedir.

---
*Driven by Logic, Powered by AI, Inspired by Racing.* 🏎️💨

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>formula student autonomous stack — ROBOTİK</h3>

<p>
  <i>Otonom sistemler ve gerçek dünya mühendisliği için geliştirilen robotik çözüm.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/formula_student_autonomous_stack#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-ROBOT%C4%B0K-C8102E?style=for-the-badge" alt="PROJECT FOCUS: ROBOTİK" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/formula_student_autonomous_stack#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
