JOYTHI NUTRITION CLUB – corrected PWA starter

Deploy:
1. Extract this ZIP.
2. Upload the CONTENTS of this folder to Netlify (index.html must be at the publish root).
3. In Firebase Authentication > Settings > Authorised domains, add:
   joythi-nutritionclub.netlify.app
4. In Firebase Authentication > Sign-in method, enable Phone and Email/Password.
5. In Authentication > Settings > SMS region policy, allow India (+91).

Owner:
- The screen displays Joythi and asks for the existing password.
- It signs in using the existing Firebase owner email mrprajwal631@gmail.com.
- The existing Firebase user must still have role="owner" in Firestore /users/{UID}.

Customer:
- Customer enters name and mobile number, receives SMS OTP, then verifies it.
- OTP sending depends on Firebase phone-auth availability, authorised domain, reCAPTCHA, SMS regional policy and quota. This code cannot force SMS delivery or bypass a billing requirement. If Firebase returns billing-not-enabled, do NOT upgrade if you do not want to; use an alternative login flow instead.

Existing Firebase project:
joythi-nutrition-club

Important limitations:
- This is a rebuilt starter using the Firebase configuration supplied earlier, not a byte-for-byte edit of the previous ZIP.
- No Firebase Storage uploads: Storage previously requested Blaze. Photo uploads remain disabled.
- Announcements and staff management are not implemented in this starter.
- Review Firestore security rules before production. The rules previously supplied are starter rules and should be tightened/tested.
- Do not share the owner password in chat.
- PWA install support is configured with icons, manifest and service worker. Chrome may show "Install app" or "Add to Home screen" depending on browser/device eligibility.
