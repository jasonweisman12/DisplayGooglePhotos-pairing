# DisplayGooglePhotos pairing page

Static sign-in relay for the DisplayGooglePhotos Android TV app, for TVs
with no browser. The TV shows a QR code to this page carrying a random
single-use topic and a PKCE challenge. The phone signs in with Google
(Web OAuth client, redirect to `callback.html`), and the callback page
relays the PKCE-bound authorization code to the TV through that topic on
ntfy.sh. The code is useless without the verifier, which never leaves
the TV. No secrets are in this repository.
