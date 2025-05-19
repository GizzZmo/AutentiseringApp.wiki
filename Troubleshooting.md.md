Her er **Troubleshooting.md**, en feilsøkingsguide for **AutentiseringApp**. Den dekker vanlige problemer med **CloudKit, GitHub, Docker og autentisering** og gir konkrete løsninger.

---

## **📜 Troubleshooting.md**
```markdown
# 🚑 Feilsøking – AutentiseringApp
Denne guiden hjelper deg med å løse vanlige problemer med **CloudKit-synkronisering, GitHub-deploy, Docker, og biometrisk autentisering**.

---

## **🔹 1️⃣ Autentisering fungerer ikke (Face ID/Touch ID)**
### **Feil: "Kunne ikke evaluere policyen"**
✅ **Mulige årsaker:**
- Enheten din **støtter ikke biometrisk autentisering**
- Face ID eller Touch ID er **deaktivert**
- Brukeren har **ikke registrert fingeravtrykk eller ansiktsdata**

✅ **Løsning:**  
1. **Sjekk innstillingene:**  
   Gå til **Innstillinger > Face ID & Passcode** og aktiver Face ID  
2. **Legg til et fingeravtrykk:**  
   Gå til **Innstillinger > Touch ID & Passcode**  
3. **Test autentisering manuelt:**  
   ```swift
   let context = LAContext()
   let success = context.canEvaluatePolicy(.deviceOwnerAuthentication, error: nil)
   print("Autentisering tilgjengelig: \(success)")
   ```
4. **Bruk fallback til passkode:**  
   ```swift
   context.localizedFallbackTitle = "Bruk passkode"
   ```

---

## **🔹 2️⃣ CloudKit fungerer ikke**
### **Feil: "CloudKit-container ikke funnet"**
✅ **Mulige årsaker:**  
- iCloud er **ikke aktivert** for appen  
- Feil i **info.plist-konfigurasjon**  
- CloudKit-container er **ikke opprettet** i Apple Developer Portal  

✅ **Løsning:**  
1. **Gå til Apple Developer Portal:**  
   https://developer.apple.com/account/resources/cloudkit  
2. **Opprett en CloudKit-container** med riktig App ID  
3. **Legg til følgende i info.plist:**  
   ```xml
   <key>NSUbiquitousContainers</key>
   <dict>
       <key>iCloud.Container</key>
       <string>iCloud.com.dittFirma.autentiseringApp</string>
   </dict>
   ```
4. **Sjekk at du bruker riktig database:**  
   ```swift
   let database = CKContainer.default().privateCloudDatabase
   ```

---

## **🔹 3️⃣ Docker-feil ved bygging**
### **Feil: "failed to read dockerfile: no such file or directory"**
✅ **Mulige årsaker:**  
- **Dockerfile mangler** eller ligger i feil katalog  
- **Feil filsti** spesifisert ved `docker build`  

✅ **Løsning:**  
1. **Sjekk at Dockerfile eksisterer:**  
   ```sh
   ls -l | grep Dockerfile
   ```
2. **Kjør Docker-build med riktig filsti:**  
   ```sh
   docker build -t autentisering-app -f Docker/Dockerfile .
   ```
3. **Rydd opp i cache og prøv på nytt:**  
   ```sh
   docker system prune -f
   docker build --no-cache -t autentisering-app .
   ```

---

## **🔹 4️⃣ GitHub-deploy feiler**
### **Feil: "remote: Repository not found"**
✅ **Mulige årsaker:**  
- **Feil URL** i `git remote add origin`  
- **Du har ikke tilgang til repoet**  

✅ **Løsning:**  
1. **Sjekk at repoet eksisterer:**  
   ```sh
   git remote -v
   ```
2. **Legg til riktig remote URL:**  
   ```sh
   git remote add origin https://github.com/GizzZmo/AutentiseringApp.git
   ```
3. **Kjør deploy manuelt:**  
   ```sh
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

---

## **🎯 Nå har du en komplett feilsøkingsguide!**
✔ **Autentisering med Face ID & Touch ID**  
✔ **CloudKit-synkronisering og tilgangsstyring**  
✔ **Docker containerbygging og feilsøking**  
✔ **GitHub-deploy og CI/CD**  

🚀 **Vil du ha en testplan for å verifisere disse løsningene automatisk?** 😊
```
Nå har du en **ferdig feilsøkingsguide** for AutentiseringApp! 🚀 **Trenger du noen spesifikke utvidelser?** 😊
```