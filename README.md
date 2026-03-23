# EtherealEssence

[![Minecraft Version](https://img.shields.io/badge/Minecraft-1.21+-brightgreen.svg)](https://www.minecraft.net)
[![Java Version](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Plugin Minecraft RPG yang menambahkan sistem peringkat berbasis pengumpulan Ethereal Essence melalui MythicMobs dan quest system.**

---

## 📑 Daftar Isi

- [Fitur Utama](#-fitur-utama)
- [Dependencies](#-dependencies)
- [Instalasi](#-instalasi)
- [Commands](#-commands)
- [Sistem Peringkat](#-sistem-peringkat)
- [Sistem Quest](#-sistem-quest)
- [Quest Skip Token](#-quest-skip-token)
- [Essence Decay](#-essence-decay)
- [Sistem Dungeon](#-sistem-dungeon)
- [PlaceholderAPI](#-placeholderapi)
- [Konfigurasi](#-konfigurasi)
- [Development](#-development)
- [Support](#-support)

---

## 🌟 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| **Veil Tier System** | 9 tingkatan peringkat (F → SSS) dengan progression berbasis essence |
| **Mob Essence Drops** | Kumpulkan essence dari MythicMobs dengan drop rate yang dapat dikonfigurasi |
| **Cleansing Altar** | Ritual naik peringkat di lokasi altar yang ditentukan |
| **Quest System** | Quest harian terkunci berdasarkan rank dengan rewards essence & money |
| **Essence Decay** | Mekanisme kehilangan essence untuk pemain rank tinggi yang tidak aktif |
| **Leaderboard** | Papan peringkat global berbasis total essence yang dikumpulkan |
| **Dungeon System** | Dungeon dengan requirement rank tertentu |
| **Double Essence** | Buff temporary untuk mendapatkan 2x essence |
| **Multi-Language** | Support Bahasa Indonesia & English |
| **Database Support** | MySQL & SQLite untuk penyimpanan data player |

---

## 📋 Dependencies

### Required (Wajib)
| Plugin | Fungsi |
|--------|--------|
| **MythicMobs** | Mob kustom yang menjatuhkan Ethereal Essence |
| **PlaceholderAPI** | Placeholder untuk scoreboard, chat, dan UI |

### Optional (Opsional)
| Plugin | Fungsi |
|--------|--------|
| **ZNPCPlus** | NPC untuk quest giver |
| **Vault** | Integrasi ekonomi (money rewards) |
| **MMOItems** | Support item gathering quests |

---

## 🚀 Installation

### Langkah Instalasi

1. **Install Dependencies**
   ```bash
   # Pastikan plugin berikut terinstall:
   - MythicMobs
   - PlaceholderAPI
   ```

2. **Copy Plugin**
   ```bash
   # Letakkan file EtherealEssence.jar ke folder:
   server/plugins/EtherealEssence.jar
   ```

3. **Generate Configuration**
   ```bash
   # Jalankan server untuk generate file konfigurasi
   # File akan terbuat di: plugins/EtherealEssence/
   ```

4. **Edit Configuration**
   ```bash
   # Edit file konfigurasi sesuai kebutuhan:
   - config.yml        : Pengaturan umum plugin
   - ranks.yml         : Definisi rank dan requirements
   - quests.yml        : Konfigurasi quest per rank
   - mob-essence.yml   : Drop rate essence per mob
   - dungeons.yml      : Lokasi dan requirement dungeon
   - lang/id.yml       : Translation Bahasa Indonesia
   - lang/en.yml       : Translation English
   ```

5. **Reload Plugin**
   ```bash
   # Gunakan command berikut untuk apply perubahan:
   /svrpg admin reload
   ```

---

## 🎮 Commands

### Player Commands

| Command | Deskripsi | Permission |
|---------|-----------|------------|
| `/svrpg` | Menampilkan daftar command yang tersedia | `ethereal.essence.use` |
| `/svrpg rank` | Cek Veil Tier saat ini | `ethereal.essence.use` |
| `/svrpg check` | Cek jumlah Ethereal Essence dan progress rank berikutnya | `ethereal.essence.use` |
| `/svrpg status` | Status lengkap: rank, essence, quest aktif, cooldown, decay warning | `ethereal.essence.use` |
| `/svrpg quest` | Lihat detail quest aktif saat ini | `ethereal.essence.use` |
| `/svrpg quest get` | Ambil quest baru dari NPC/lokasi quest | `ethereal.essence.use` |
| `/svrpg cleanse` | Naik rank (hanya bisa digunakan di Cleansing Altar) | `ethereal.essence.use` |
| `/svrpg leaderboard [halaman]` | Lihat papan peringkat pemain top | `ethereal.essence.use` |
| `/svrpg dungeon` | Lihat daftar dungeon yang tersedia | `ethereal.essence.use` |
| `/svrpg skip-quest` | Lewati quest aktif menggunakan Quest Skip Token | `ethereal.essence.use` |

### Admin Commands

| Command | Deskripsi | Permission |
|---------|-----------|------------|
| `/svrpg admin` | Menampilkan daftar admin commands | `ethereal.essence.admin` |
| `/svrpg admin reload` | Reload semua konfigurasi plugin | `ethereal.essence.admin` |
| `/svrpg admin config <setting> <value>` | Ubah setting konfigurasi secara langsung | `ethereal.essence.admin` |
| `/svrpg admin setaltar` | Set lokasi Cleansing Altar di posisi player | `ethereal.essence.admin` |
| `/svrpg admin setquestloc` | Set lokasi pengambilan quest di posisi player | `ethereal.essence.admin` |
| `/svrpg admin resetquest <player>` | Reset quest player yang sedang aktif | `ethereal.essence.admin` |
| `/svrpg admin setrank <player> <rank>` | Set rank player secara manual (F/E/D/C/B/A/S/SS/SSS) | `ethereal.essence.admin` |
| `/svrpg admin addessence <player> <jumlah>` | Tambah essence ke player (support double essence buff) | `ethereal.essence.admin` |
| `/svrpg admin setdungeonloc <nama>` | Set lokasi dungeon di posisi player | `ethereal.essence.admin` |
| `/svrpg admin setdungeonrank <nama> <rank>` | Set rank requirement untuk dungeon | `ethereal.essence.admin` |
| `/svrpg admin tpdungeon <player> <nama>` | Teleport player ke dungeon | `ethereal.essence.admin` |
| `/svrpg admin deldungeon <nama>` | Hapus dungeon dari konfigurasi | `ethereal.essence.admin` |
| `/svrpg admin doubleessence <player> <menit>` | Berikan buff 2x essence untuk durasi tertentu | `ethereal.essence.admin` |
| `/svrpg admin give-skip-quest <player> [amount]` | Berikan Quest Skip Token ke player | `ethereal.essence.admin` |
| `/svrpg reward <player> <rank>` | Berikan reward rank kepada player | `ethereal.essence.admin` |
| `/svrpg validate <player/system>` | Validasi data player atau sistem plugin | `ethereal.essence.admin` |

---

## 🏆 Sistem Peringkat

### Cara Naik Rank

1. **Kumpulkan Essence**
   - Bunuh MythicMobs untuk mendapatkan Ethereal Essence
   - Setiap mob memberikan jumlah essence yang berbeda
   - Drop rate dapat dikonfigurasi di `mob-essence.yml`

2. **Penuhi Requirement**
   - Pastikan essence mencukupi untuk rank berikutnya
   - Cek progress dengan `/svrpg check`

3. **Lakukan Ritual Cleansing**
   - Pergi ke **Cleansing Altar** (lokasi di-set admin)
   - Gunakan command `/svrpg cleanse`
   - Jika berhasil, rank akan naik dengan efek visual

### Veil Tiers

| Tier | Display Name | Essence Required | Reward |
|------|--------------|------------------|--------|
| **F** | Novice Veil | 0 (Starting) | - |
| **E** | Apprentice Veil | 1,000 | +5 Max Mana |
| **D** | Journeyman Veil | 5,000 | +0.5 HP Regen/s |
| **C** | Adept Veil | 15,000 | +2% Magic Resist |
| **B** | Expert Veil | 35,000 | +5 Movement Speed |
| **A** | Master Veil | 75,000 | +5% Crit Chance |
| **S** | Legendary Veil | 150,000 | +10% Class Passive |
| **SS** | Mythic Veil | 300,000 | +1 Rune Slot |
| **SSS** | Transcendent Veil | 500,000 | Custom Aura |

> **Note:** Reward dapat dikonfigurasi di `ranks.yml`

---

## 🎯 Sistem Quest

### Mekanisme Quest

- **Rank-Based**: Quest yang tersedia tergantung rank player
- **Random Assignment**: Quest di-random dari pool quest untuk rank tersebut
- **Cooldown**: 30 menit antara quest (configurable di `config.yml`)
- **Types**:
  - **KILL_MOB**: Bunuh sejumlah mob tertentu
  - **GATHER_ITEM**: Kumpulkan item tertentu
  - **GATHER_MMOITEM**: Kumpulkan item dari MMOItems

### Cara Menggunakan Quest

1. **Ambil Quest**
   - Klik NPC Quest (ZNPCPlus) ATAU
   - Gunakan `/svrpg quest get` di lokasi quest

2. **Selesaikan Objective**
   - Progress otomatis terupdate saat kill mob / gather item
   - Cek progress dengan `/svrpg quest` atau `/svrpg status`

3. **Claim Reward**
   - Reward otomatis diberikan saat quest selesai
   - Essence, Money, dan item rewards langsung masuk inventory

### Contoh Quest Configuration

```yaml
quests-by-rank:
  F:
    F_SLAY_INFERNAL_KNIGHT:
      name: '&7Pembersihan Dasar: Infernal Knight'
      description:
        - '&7Basmi Infernal Knight untuk memulai perjalananmu.'
      type: 'KILL_MOB'
      objective:
        mob-id: 'InfernalKnight'
        amount: 25
      reward:
        essence: 50
        money: 100
        items: []
```

---

## 🎫 Quest Skip Token

**Quest Skip Token** adalah item khusus yang memungkinkan player melewati quest aktif tanpa menyelesaikannya.

### Cara Mendapatkan Token

- **Admin Only**: Hanya bisa diberikan melalui command admin
- **Command**: `/svrpg admin give-skip-quest <player> [amount]`

### Cara Menggunakan Token

**Metode 1: Klik Kanan**
1. Pegang Quest Skip Token di tangan
2. Klik kanan (Right-Click)
3. Quest aktif akan di-skip

**Metode 2: Command**
1. Ketik `/svrpg skip-quest`
2. Quest aktif akan di-skip

### Mekanisme Skip Quest

✅ **Yang Terjadi Setelah Skip:**
- Quest aktif dihapus
- Cooldown 30 menit tetap berlaku
- Token berkurang 1
- Player bisa ambil quest baru setelah cooldown

❌ **Yang Tidak Bisa Dilakukan:**
- Skip tanpa token
- Skip jika tidak punya quest aktif
- Skip jika masih dalam cooldown

### Item Properties

```
Name: &6&lQuest Skip Token
Lore:
  - '&7Klik kanan untuk melewati'
  - '&7quest aktifmu!'
  - '&8&lHanya bisa digunakan'
  - '&8&ljika memiliki quest aktif.'
Material: Paper
Custom Model Data: Configurable
```

---

## ⚠️ Essence Decay

**Essence Decay** adalah mekanisme kehilangan essence untuk player rank tinggi yang tidak aktif.

### Tier yang Terkena Decay

- **Rank A+**: Master Veil dan di atasnya
- **Rank SS+**: Mythic Veil dan di atasnya
- **Rank SSS**: Transcendent Veil

### Mekanisme Decay

| Rank | Waktu Tanpa Login | Essence Lost |
|------|-------------------|--------------|
| A | 7 hari | 5% |
| S | 5 hari | 10% |
| SS | 3 hari | 15% |
| SSS | 2 hari | 20% |

### Decay Warning

Player akan mendapat warning di `/svrpg status` atau `/svrpg check`:
```
⚠ Peringatan Essence Decay:
  > Ketidaktotikan selama 3 hari lagi akan menyebabkan hilangnya essence!
```

### Cara Menghindari Decay

- Login minimal 1x dalam periode aman
- Essence Decay di-reset saat login
- Warning akan muncul jika mendekati threshold

---

## 🏛️ Sistem Dungeon

### Fitur Dungeon

- **Rank Requirement**: Setiap dungeon memiliki minimum rank
- **Teleport System**: Admin bisa teleport player ke dungeon
- **Configurable Locations**: Set lokasi dungeon dengan command

### Command Dungeon

| Command | Deskripsi |
|---------|-----------|
| `/svrpg dungeon` | Lihat daftar dungeon tersedia dengan requirement |
| `/svrpg admin setdungeonloc <nama>` | Set lokasi dungeon |
| `/svrpg admin setdungeonrank <nama> <rank>` | Set rank requirement |
| `/svrpg admin tpdungeon <player> <nama>` | Teleport player ke dungeon |
| `/svrpg admin deldungeon <nama>` | Hapus dungeon |

### Contoh Dungeon Configuration

```yaml
dungeons:
  InfernalKeep:
    location:
      world: world
      x: 100.5
      y: 64.0
      z: -200.5
    rank-requirement: 'B'
    description: 'Dungeon api dengan Infernal Knights'
```

---

## 💎 PlaceholderAPI

### Basic Placeholders

| Placeholder | Deskripsi | Contoh Output |
|-------------|-----------|---------------|
| `%ethereal_rank%` | Veil Tier saat ini | `Master Veil` |
| `%ethereal_essence%` | Jumlah essence | `75000` |
| `%ethereal_essence_needed%` | Essence untuk rank berikutnya | `75000` |
| `%ethereal_next_rank%` | Nama rank berikutnya | `Legendary Veil` |

### Quest Placeholders

| Placeholder | Deskripsi | Contoh Output |
|-------------|-----------|---------------|
| `%ethereal_quest_status%` | Status quest | `Active` / `None` |
| `%ethereal_quest_name%` | Nama quest aktif | `Pembersihan Dasar` |
| `%ethereal_quest_objective%` | Progress objective | `Kill 15/25 Mobs` |
| `%ethereal_cooldown%` | Sisa cooldown quest | `15:30` |

### Leaderboard Placeholders

| Placeholder | Deskripsi |
|-------------|-----------|
| `%ethereal_leaderboard_top_1_player%` | Nama player rank #1 |
| `%ethereal_leaderboard_top_1_essence%` | Essence player rank #1 |
| `%ethereal_leaderboard_top_X_player%` | Nama player rank X (1-100) |
| `%ethereal_leaderboard_top_X_essence%` | Essence player rank X (1-100) |

---

## ⚙️ Konfigurasi

### File Konfigurasi

| File | Fungsi | Path |
|------|--------|------|
| `config.yml` | Pengaturan umum plugin | `plugins/EtherealEssence/` |
| `ranks.yml` | Definisi rank, requirements, rewards | `plugins/EtherealEssence/` |
| `quests.yml` | Quest definitions per rank | `plugins/EtherealEssence/` |
| `mob-essence.yml` | Essence drop amounts per mob | `plugins/EtherealEssence/` |
| `dungeons.yml` | Dungeon locations & requirements | `plugins/EtherealEssence/` |
| `lang/id.yml` | Translation Bahasa Indonesia | `plugins/EtherealEssence/lang/` |
| `lang/en.yml` | Translation English | `plugins/EtherealEssence/lang/` |

### Pengaturan Penting (config.yml)

```yaml
settings:
  # Virtual = essence sebagai poin, Item = drop item fisik
  essence-drop-type: 'VIRTUAL'
  
  # Interval auto-save data player (detik)
  save-interval: 300

quest-settings:
  # Cooldown quest dalam menit
  receive-cooldown-minutes: 30

cleansing-altar-location:
  world: Spawn
  x: 37.5
  y: 40.0
  z: -142.5
  range: 5.0  # Jarak maksimal dari altar

quest-location:
  world: Spawn
  x: 43.5
  y: 30.0
  z: -142.7
  range: 5.0  # Jarak maksimal dari lokasi quest
```

---

## 🔧 Development

### Requirements

- **Java 21+**
- **Maven 3.6+**
- **Git**

### Building from Source

```bash
# 1. Clone repository
git clone https://github.com/syadd/EtherealEssence.git
cd EtherealEssence

# 2. Build dengan Maven
mvn clean package

# 3. Output JAR ada di:
# target/EtherealEssence-1.jar
```

### Project Structure

```
src/main/java/syadd/etherealEssence/
├── api/                    # Public API untuk developer lain
├── commands/               # Command handlers
│   ├── EECommand.java      # Main command executor
│   ├── AdminCommand.java   # Admin commands
│   ├── RewardCommand.java  # Reward command
│   └── ValidateCommand.java # Validate command
├── config/                 # Configuration management
│   └── ConfigurationManager.java
├── data/                   # Player data management
│   ├── PlayerData.java
│   └── PlayerDataManager.java
├── integration/            # Plugin integrations
│   ├── EtherealEssenceExpansion.java  # PlaceholderAPI expansion
│   └── MMOItemsIntegration.java       # MMOItems support
├── items/                  # Custom items
│   └── QuestSkipTokenManager.java     # Quest Skip Token
├── listeners/              # Event listeners
│   └── QuestSkipTokenListener.java    # Token click listener
├── mechanics/              # Game mechanics
│   ├── CleansingAltar.java           # Altar system
│   ├── DungeonTeleportManager.java   # Dungeon teleport
│   ├── EssenceDecayManager.java      # Decay system
│   ├── MobEssenceManager.java        # Mob drop system
│   └── DoubleEssenceManager.java     # 2x essence buff
├── quests/                 # Quest system
│   ├── QuestData.java      # Quest data structure
│   └── QuestManager.java   # Quest management
├── stats/                  # Statistics & leaderboard
│   ├── LeaderboardManager.java
│   └── StatisticManager.java
├── tiers/                  # Rank system
│   ├── VeilTierManager.java
│   ├── TierSystemManager.java
│   └── VeilTierUtils.java
└── util/                   # Utilities
    ├── ConfigManager.java
    ├── LanguageManager.java
    └── Messages.java
```

---

## 📚 Documentation

| Document | Deskripsi |
|----------|-----------|
| [Configuration Guide](docs/CONFIGURATION.md) | Panduan konfigurasi lengkap semua file YML |
| [API Documentation](docs/API.md) | Dokumentasi API untuk developer |
| [Database Setup](docs/DATABASE.md) | Setup MySQL & SQLite |
| [Quest System](docs/QUESTS.md) | Panduan lengkap sistem quest |
| [Permissions](docs/PERMISSIONS.md) | Daftar lengkap permissions |
| [Placeholders](docs/PLACEHOLDERS.md) | Semua PlaceholderAPI placeholders |

---

## 🤝 Contributing

Kontribusi sangat diterima! Silakan ikuti panduan berikut:

### Cara Berkontribusi

1. **Fork repository**
2. **Buat branch feature**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit perubahan**
   ```bash
   git commit -m 'feat: add amazing feature'
   ```
4. **Push ke branch**
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Buka Pull Request**

### Commit Message Convention

- `feat:` - Fitur baru
- `fix:` - Bug fix
- `docs:` - Dokumentasi
- `style:` - Formatting
- `refactor:` - Refactoring code
- `test:` - Menambah test
- `chore:` - Maintenance

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
Copyright (c) 2024 Syadd

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

---

## 🙏 Credits

| Role | Name |
|------|------|
| **Author** | Syadd |
| **Dependencies** | MythicMobs, PlaceholderAPI, HikariCP |
| **Inspired by** | MMORPG progression systems |

---

## 📞 Support

Jika mengalami masalah, ikuti troubleshooting berikut:

### Troubleshooting Steps

1. **Check Dependencies**
   ```bash
   # Pastikan plugin berikut terinstall dan aktif:
   - MythicMobs
   - PlaceholderAPI
   ```

2. **Review Configuration**
   - Baca [Configuration Guide](docs/CONFIGURATION.md)
   - Cek syntax YML di `config.yml`

3. **Check Server Logs**
   ```bash
   # Lihat error di console:
   - logs/latest.log
   ```

4. **Validate System**
   ```bash
   # Gunakan command validate:
   /svrpg admin validate system
   /svrpg admin validate player <nama>
   ```

5. **Reload Plugin**
   ```bash
   /svrpg admin reload
   ```

6. **Open Issue**
   - Buat issue di GitHub dengan detail error
   - Sertakan log error dan konfigurasi

### Contact

- **GitHub Issues**: [Create new issue](https://github.com/syadd/EtherealEssence/issues)
- **Discord**: [Join server Discord](#)

---

<p align="center">
  <strong>⭐ Star this repository if you find it useful!</strong>
</p>

<p align="center">
  <em>Dibuat dengan ❤️ untuk komunitas Minecraft Indonesia</em>
</p>
