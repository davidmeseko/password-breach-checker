# Password Breach Checker

A Python cybersecurity tool that checks if a password has been exposed in a known data breach using the HaveIBeenPwned API.

## How it works
- Takes a password as input
- Hashes it using SHA1
- Sends only the first 5 characters of the hash to the API (k-anonymity)
- The actual password is never sent over the internet
- Checks if the full hash appears in the API response
- Reports how many times the password has been breached

## Features
- Privacy-safe API calls using k-anonymity
- Real-time breach detection against 600 million+ compromised passwords
- Multiple password checks in one session
- Clear breach count reporting

## How to run
pip install requests
python PasswordChecker

## Technologies Used
- Python
- requests library
- hashlib (SHA1 hashing)
- HaveIBeenPwned API
