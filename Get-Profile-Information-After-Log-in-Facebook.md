    func loginButton(_ loginButton: FBSDKLoginButton!, didCompleteWith result: FBSDKLoginManagerLoginResult!, error: NSError!) 
         {

    if ((error) != nil) {
        // Process error
    } else if result.isCancelled {
        // Handle cancellations
    } else {
        let graphRequest : FBSDKGraphRequest = FBSDKGraphRequest(graphPath: "me", parameters: ["fields" : "id, email, name"])
        graphRequest.start(completionHandler: { (connection, result, error) -> Void in
            if ((error) != nil) {
                print("Error: \(error)")
            } else {
                if let user : NSString = result!.value(forKey: "name") as? NSString {
                    //print("user2: \(user)")
                    self.userLabel.text = "Logged in as \(user)"
                }
                if let id : NSString = result!.value(forKey: "id") as? NSString {
                    self.fbId = id
                    //print("id: \(id)")
                }
                if let email : NSString = result!.value(forKey: "email") as? NSString {
                    print("email: \(email)")
                }
            }
        })
       }
     }

https://stackoverflow.com/questions/38660979/fbsdkloginmanagerloginresult-valueforundefinedkey-when-trying-to-get-users-emai?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
