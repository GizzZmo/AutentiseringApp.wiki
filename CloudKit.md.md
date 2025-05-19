Her er innholdet i **CloudKit.md**, som beskriver hvordan CloudKit brukes i applikasjonen:  

---

## **📜 CloudKit.md**  
```markdown
# 🌍 CloudKit-integrasjon
CloudKit er en skyplattform fra Apple som gir mulighet for **sanntidssynkronisering, deling av brukerdata og tilgangsstyring**.  

## **🔹 Funksjoner**
✅ **Synkroniser data på tvers av enheter**  
✅ **Sanntidsoppdatering med CloudKit Subscriptions**  
✅ **Deling av data med CKShare**  
✅ **Tilgangsstyring for forskjellige brukere**  

---

## **1️⃣ Oppsett av CloudKit**
For å bruke CloudKit må du:
1. **Aktivere iCloud Capability** i Xcode (`Signing & Capabilities > iCloud`)
2. **Opprette en CloudKit Container** i Apple Developer Portal
3. **Legge til CloudKit i info.plist**:
   ```xml
   <key>NSUbiquitousContainers</key>
   <dict>
       <key>iCloud.Container</key>
       <string>iCloud.com.dittFirma.autentiseringApp</string>
   </dict>
   ```

---

## **2️⃣ Synkronisering av data**
Bruk `CKContainer.default().privateCloudDatabase` for å lagre brukerdata:
```swift
let database = CKContainer.default().privateCloudDatabase

func saveUserData(userID: String, authStatus: Bool) {
    let record = CKRecord(recordType: "UserAuthData")
    record["userID"] = userID
    record["authStatus"] = authStatus

    database.save(record) { _, error in
        if let error = error {
            print("❌ Feil ved lagring: \(error.localizedDescription)")
        } else {
            print("✅ Data lagret i CloudKit!")
        }
    }
}
```

---

## **3️⃣ Sanntidsoppdatering med CloudKit Subscriptions**
Bruk `CKQuerySubscription` for å overvåke endringer:
```swift
let subscription = CKQuerySubscription(
    recordType: "UserAuthData",
    predicate: NSPredicate(value: true),
    options: [.firesOnRecordCreation, .firesOnRecordUpdate]
)

let notificationInfo = CKSubscription.NotificationInfo()
notificationInfo.shouldSendContentAvailable = true
subscription.notificationInfo = notificationInfo

database.save(subscription) { _, error in
    if let error = error {
        print("❌ Feil ved oppsett av abonnement: \(error.localizedDescription)")
    } else {
        print("✅ CloudKit Subscription aktiv!")
    }
}
```

---

## **4️⃣ Deling av data med CKShare**
For å **dele brukerdata med andre brukere**, bruk `CKShare`:
```swift
func shareRecord(recordID: CKRecord.ID, completion: @escaping (CKShare?) -> Void) {
    database.fetch(withRecordID: recordID) { record, error in
        guard let record = record else {
            completion(nil)
            return
        }

        let share = CKShare(rootRecord: record)
        share.publicPermission = .readWrite

        let participant = CKShare.Participant()
        participant.permission = .readOnly
        share.addParticipant(participant)

        database.save(share) { savedShare, error in
            if let error = error {
                print("❌ Feil ved deling: \(error.localizedDescription)")
                completion(nil)
            } else {
                print("✅ Data delt via CKShare!")
                completion(savedShare)
            }
        }
    }
}
```

---

### **🎯 Nå har du:**
✔ **CloudKit-integrasjon for datalagring og synkronisering**  
✔ **Sanntidsoppdateringer med CloudKit Subscriptions**  
✔ **Deling av data mellom brukere med CKShare**  

Vil du ha en **avansert tilgangsstyring for CKShare** også? 😊🚀
```  
🚀 Nå har du en komplett oversikt over CloudKit.md! 🚀 **Vil du ha en guide til feilsøking av CloudKit også?** 😊  
```  
