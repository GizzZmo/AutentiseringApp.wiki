let cloudManager = CloudKitSharingManager()
cloudManager.shareRecord(recordID: CKRecord.ID(recordName: "UserData")) { share in
    print("✅ Deling fullført: \(String(describing: share))")
}