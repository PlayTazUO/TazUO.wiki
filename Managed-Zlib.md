# Zlib
The UO network protocol and file loading system use various zlib compression methods. These are generally provided by your OS. On some unix systems these were causing silent client crashes(No crash logs generated).
If you are experiencing this, try enabling force managed zlib.

<img width="686" height="421" alt="image" src="https://github.com/user-attachments/assets/60f0c2f3-60ac-4576-ab50-e95ece4fa442" />


## On windows?
You may need to install c++ redistributable: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-180#latest-supported-redistributable-version