# PCB Workshop — T3 Vakfı 🛠️

Bu repository, **T3 Vakfı** tarafından Çankaya'da düzenlenen PCB (Printed Circuit Board) tasarımı workshopu kapsamında **KiCad 9.0** ile hazırlanan iki farklı devre tasarımını içermektedir.

---

## 📁 Proje Yapısı

```
├── cankaya_pcb/          # Proje 1: LED + Direnç Devresi
│   ├── cankaya_pcb.kicad_sch    # Şematik dosyası
│   ├── cankaya_pcb.kicad_pcb    # PCB layout dosyası
│   ├── cankaya_pcb.kicad_pro    # Proje dosyası
│   └── cankaya_pcb.kicad_prl    # Lokal kurallar
│
└── flipflop/             # Proje 2: 555 Timer Monostable Devre
    ├── flipflop.kicad_sch       # Şematik dosyası
    ├── flipflop.kicad_pcb       # PCB layout dosyası
    ├── flipflop.kicad_pro       # Proje dosyası
    └── flipflop.kicad_prl       # Lokal kurallar
```

---

## ⚡ Proje 1: LED + Direnç Devresi (`cankaya_pcb`)

Temel bir LED sürücü devresidir. Güç girişinden gelen akımı direnç üzerinden LED'e ileten basit bir devre olup PCB tasarımına giriş amacıyla tasarlanmıştır.

### Bileşenler

| Referans | Değer | Footprint |
|----------|-------|-----------|
| J1 | Screw Terminal 1x02 | Phoenix MKDS-1.5, 5.08mm pitch |
| R1 | 350 Ω | Axial DIN0411, L9.9mm |
| D2 | LED | LED THT, D3.0mm Horizontal |

### Devre Açıklaması

- **J1** → 2 pinli vida terminali ile güç girişi sağlanır.
- **R1 (350 Ω)** → LED'e uygulanan akımı sınırlar.
- **D2** → Çıkış göstergesi olarak ışık saçar.

### PCB Özellikleri

- **Kart kalınlığı:** 1.6 mm
- **Katman sayısı:** 2 (F.Cu / B.Cu)
- **Araç:** KiCad 9.0

---

## ⚡ Proje 2: 555 Timer Devresi (`flipflop`)

NE555 / NA555P entegresini kullanan bir **monostable (tek kararlı)** devredir. Butona basıldığında LED'i belirli bir süre boyunca yakıp söndürür. RC zaman sabiti ile gecikme süresi ayarlanabilir.

### Bileşenler

| Referans | Değer | Açıklama | Footprint |
|----------|-------|----------|-----------|
| U1 | NA555P | 555 Timer entegresi | DIP-8, W7.62mm |
| SW1 | SW_Push | Anlık buton | KSA Tactile SPST |
| C1 | 4.7 µF | Zamanlama kondansatörü | Axial, L10mm |
| R1 | 220 Ω | LED seri direnci | SIP4 |
| R2 | 220 Ω | Çekme direnci | SIP4 |
| R3 | 33 kΩ | Zamanlama direnci | SIP4 |
| R4 | 1 kΩ | Tetikleme direnci | SIP4 |
| D1, D2 | LED | Durum göstergeleri | THT Vertical |

### Devre Açıklaması

- **SW1** → 555'in TRIG (pin 2) ucunu tetikler.
- **R3 + C1** → `t ≈ 1.1 × R × C` formülüyle gecikme süresi belirlenir (~170 ms).
- **D1 / D2** → OUTPUT (pin 3) durumuna göre yanar/söner.
- **+12V** → Güç kaynağı olarak kullanılır.

### PCB Özellikleri

- **Kart kalınlığı:** 1.6 mm (standart)
- **Katman sayısı:** 2 (F.Cu / B.Cu)
- **Araç:** KiCad 9.0

---

## 🛠️ Araçlar ve Gereksinimler

- [KiCad 9.0](https://www.kicad.org/) — Şematik ve PCB düzenleme
- KiCad standart kütüphaneleri:
  - `Connector`, `Device`, `power` (şematik)
  - `LED_THT`, `Resistor_THT`, `Capacitor_THT`, `Package_DIP`, `Button_Switch_THT`, `TerminalBlock_Phoenix` (footprint)

---

## 🚀 Nasıl Açılır?

1. KiCad 9.0'ı bilgisayarınıza kurun.
2. İlgili `.kicad_pro` dosyasını KiCad ile açın.
3. **Schematic Editor** ile şematiği, **PCB Editor** ile layout'u inceleyebilirsiniz.
4. **Gerber** üretmek için: `File → Fabrication Outputs → Gerbers`

---

## 📚 Workshop Hakkında

Bu çalışmalar, **T3 Vakfı** tarafından Çankaya'da düzenlenen PCB tasarım workshopu kapsamında üretilmiştir.

- Şematik çizim (Schematic Capture)
- Netlist oluşturma
- Footprint atama
- PCB layout ve yönlendirme (Routing)
- Design Rule Check (DRC)

---

*KiCad 9.0 · 26 Nisan 2025*
