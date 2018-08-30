This wiki is for discussion of approaches to integrating strong authentication into payments flows.
This wiki is for discussion purposes and does not represent consensus. Questions? Contact the Web Payments Working Group (public-payments-wg@w3.org).

# Background

* In a variety of contexts (e.g., PSD2 in Europe, 3D-Secure from EMVCo), strong authentication plays an increasingly important role in payments flows.
* Some approaches to strong authentication involve device fingerprinting (e.g., through JavaScript).
* W3C is also working with the FIDO Alliance on WebAuthentication. 
* The usual tensions between security, privacy, and usability are present:
  * WebAuthentication supports a variety of strong assurances, but requires enrollment.
  * Device fingerprinting (e.g., as envisioned by 3D-Secure 2) reduces user friction but involves sharing information about the user silently with third parties (issuing banks).

# Goals

* Build shared understanding of authentication options and good practices
* Determine whether new browser capabilities (e.g., user confidence scoring or an API to make user data available to payment handlers with user consent) would offer better tradeoffs between security, privacy, and usability.
* Promote privacy-protecting practices.

# Good Practices