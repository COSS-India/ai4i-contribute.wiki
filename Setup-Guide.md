# **Setup Guide**

### **Mobile**

* Install Flutter
* Run:
  ```
  flutter pub get
  ```
* Configure environment files
* Run app: `flutter run` or build APK
* Enable mic + audio permissions

---

### **Backend**

* Install dependencies:
  ```
  pip install -r requirements.txt
  ```
* Configure `.env` storage paths
* Create upload folders
* Start server:
  ```
  uvicorn main:app --reload
  ```
