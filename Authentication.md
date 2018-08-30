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

## Cascade of approaches

* Web Authentication
* If not supported, then browser API to provide device data to validated payment handlers
* If not supported, then JavaScript device fingerprinting

## Web Authentication User Experience

* Under CTAP2, it will be possible to use a single device touch for 2-factor authentication (e.g., biometric input that represents possession of a device and information about the user).
* Where it is necessary to use a password as part of 2-factor authentication, users can take advantage of the browser's password manager to reuse stored credentials.

# On a browser API to provide device data to validated payment handlers

## Benefits

* Users can explicitly consent to sharing data with payment handlers. This is more transparent than sharing data with unidentified parties.
* A standard API would lower the cost for developers, replacing JavaScript data gathering.
* Payment handler validation can be distributed to payment method owners. For example, a payment method owner might use a payment method manifest to whitelist payment handlers that are authorized to invoke a device-data API.

## How it might work

* Payment handler receives control from browser via Payment Handler API.
* Payment handler invokes a method to request device data. The payment handler can request specific fields (or "all") from a standardized data set.
* Browser confirms payment handler is authorized to request data, returns data (or error). Browser may not return all the data that was requested for a variety of reasons (e.g., user chooses not to share a piece of information).