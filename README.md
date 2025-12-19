# CanteenGo - Praktikum Pemrograman Mobile 2

## Identitas
- Nama: SABRAN JAMILA
- NPM: 085023011
- Mata Kuliah: Praktikum Pemrograman Mobile 2

Aplikasi ini menggunakan pola feature-first dengan layer presentation, domain, data, dan core. Data menu diambil dari Supabase, disimpan ke cache Isar, lalu state dikelola melalui Riverpod.

## Menjalankan Proyek
```bash
flutter pub get
flutter run \
  --dart-define SUPABASE_URL=https://<project>.supabase.co \
  --dart-define SUPABASE_ANON_KEY=<anon_key>
```

## Ringkas Struktur
```
lib/src/features/menu/
  data/
    dto/menu_item_dto.dart      // mapping row Supabase ke domain
    repo/menu_repo.dart         // fetch + cache ke Isar
    local/menu_item_isar.dart   // schema Isar
  domain/
    models/menu_item.dart       // domain model (freezed)
    usecases/refresh_menu.dart  // use case sederhana
  presentation/
    controllers/menu_controller.dart
    widgets/menu_card.dart, menu_grid.dart
    screens/menu_screen.dart
core/
  network/supabase_client.dart
  storage/isar_db.dart, local_store.dart
```

## Pengujian
```bash
flutter test
```

## Screenshot Aplikasi & Supabase
- Menu
  ![Menu](screenshots/menu.jpg)
- Pesanan
  ![Pesanan](screenshots/pesanan.jpg)
- Keranjang
  ![Keranjang](screenshots/keranjang.jpg)
- Tabel Supabase `menu_items`
  ![Supabase menu_items](screenshots/supabase-table.png)
