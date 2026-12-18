# ContactsReader

An Android application demonstrating how to access and read device contacts using Android's built-in **Content Provider** (`ContactsContract`) with proper runtime permissions handling.

---

## 📋 Features

- **Runtime Permissions**: Requests `android.permission.READ_CONTACTS` at runtime before querying data.
- **ContentResolver Query**: Uses `ContentResolver` to query `ContactsContract.CommonDataKinds.Phone.CONTENT_URI` for contact names and phone numbers.
- **Alphabetical Sorting**: Sorts contacts alphabetically by display name (`DISPLAY_NAME ASC`).
- **UI List Display**: Displays retrieved contacts in a clean `ListView`.

---

## 🛠️ Project Structure

```text
app/src/main/
├── AndroidManifest.xml                        # Declares READ_CONTACTS permission
├── java/com/example/contactsreader/
│   └── MainActivity.java                      # Handles runtime permissions & ContentResolver queries
└── res/layout/
    └── activity_main.xml                      # Layout containing Load Contacts button and ListView
```

---

## 📱 How It Works

1. **Permission Declaration**: The `READ_CONTACTS` permission is declared in `AndroidManifest.xml`.
2. **Permission Check**: When the user clicks **Load Contacts**, `MainActivity` checks whether `READ_CONTACTS` permission has already been granted using `ContextCompat.checkSelfPermission()`.
3. **Permission Request**: If permission is not granted, `ActivityCompat.requestPermissions()` presents a system dialog to the user.
4. **Query Execution**: Once granted, `loadContacts()` executes a `query()` on `ContactsContract.CommonDataKinds.Phone.CONTENT_URI` specifying display name and phone number projections.
5. **Data Rendering**: Query results from the returned `Cursor` are converted to an `ArrayList<String>` and displayed using an `ArrayAdapter` in the `ListView`.

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (Jellyfish or newer recommended)
- Android Emulator (API 24+) or physical Android device
- Java Development Kit (JDK 17+)

### Steps to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Mumo-09/ContactsReader.git
   ```
2. Open the project in **Android Studio**.
3. Create or start an Android Emulator with test contacts added via the built-in Contacts app.
4. Build and run the app.
5. Tap **Load Contacts** and grant the permission prompt to view contacts.
