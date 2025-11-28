# **BOLO Component**

The **BOLO Component** is responsible for collecting speech recordings.

### **Workflow (5-item Contribution)**

1. Select **BOLO** and language
2. Backend returns **5 prompts**
3. User records audio
4. Re-record / playback / retry allowed
5. **Submit = counts**
6. **Skip/Report = replace item**
7. Session completes after **5 valid submissions**

### **Workflow (25-item Validation)**

1. Select **BOLO** and language
2. Backend returns **25 prompts**
3. User listens to the audio and compares to the given text
4. If the audio matches the text, mark as correct
5. If Audio does not match the text, the user selects "needs change" and records correct audio.
6. Re-record / playback / retry allowed
7. **Submit = counts**
8. **Skip/Report = replace item**
9. Session completes after **25 validations**

---

# **SUNO Component**

### **Transcription (5 items)**

* Listen to audio
* Type transcription in the **correct script**
* Skip/report supported
* Complete after **5 submissions**

### **Validation (25 items)**

* Listen + review existing transcription
* Mark **Correct** or **Needs Change**
* Script rules strictly enforced
* Skip/report supported
* Complete after **25 submissions**

---

# **Likho Component**

### **Translations (5 items)**

* Read the text in the first chosen language
* Type translation in the second language using the **correct script**
* Skip/report supported
* Complete after **5 submissions**

### **Validation (25 items)**

* Read + review existing translation
* Mark **Correct** or **Needs Change**
* Script rules strictly enforced
* Skip/report supported
* Complete after **25 submissions**

---

# **DEKHO Component**

### **Transcription (5 items)**

* Read the text in the image
* Type transcription in the **correct script**
* Skip/report supported
* Complete after **5 submissions**

### **Validation (25 items)**

* Read + review existing transcription
* Mark **Correct** or **Needs Change**
* Script rules strictly enforced
* Skip/report supported
* Complete after **25 submissions**
