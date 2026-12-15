MIAMI METRO — WRITEUP
Category: Web Exploitation
Difficulty: Medium

OVERVIEW

Miami Metro is a black-box employee portal. The intended chain is to obtain a normal account and token, recover the token-signing secret offline, forge an administrator identity, then use the administrator-only Advanced Records Search to uncover an archived employee and extract an attached JPEG. The final evidence is in that JPEG's EXIF metadata, not in the admin dashboard.

This writeup was reconstructed from the supplied source archive and seed asset. The source and image were inspected locally; the full chain was not reproduced against a running container in this session.

1. REGISTER AND LOG IN

Register a normal user through the portal's registration form/API and log in. The login response contains a bearer token. The application uses JWTs, and the token contains claims including a subject (user ID), username, role, issuer, issued-at time, and expiry.

The token is signed using HS256, a symmetric signing algorithm. With HS256, the signing and verification key is the same secret. The token's payload is encoded, not encrypted; its signature is what prevents undetected changes to the claims.

2. RECOVER THE SIGNING SECRET OFFLINE

The deployment configuration sets JWT_SECRET_KEY to the weak value `trustno1`. The application does not expose this value through an ordinary response, but a captured token provides the data needed to test candidate secrets offline: the token's signing input and signature can be checked against candidate keys.

A wordlist-based JWT HMAC attack can test likely passwords without repeatedly querying the portal. Tools commonly used for this task include Hashcat's JWT mode, John the Ripper's HMAC-SHA256 format, or jwt_tool's dictionary mode. The supplied deployment comments identify `trustno1` as the intended secret and indicate that it is present in the RockYou wordlist.

Once the candidate secret is found, the token signature can be reproduced locally. This does not involve brute-forcing the portal's login endpoint.

3. FORGE AN ADMINISTRATOR TOKEN

The authentication code verifies JWT signatures using HS256, requires the configured issuer, and requires the `exp`, `iat`, `sub`, and `role` claims. It then uses the verified role claim for authorization: admin routes require `role=admin`.

Because the recovered secret permits valid HS256 signatures to be generated, a token can be re-signed with an administrator role claim. Keep the original subject/user ID and required issuer/time claims consistent with the application's validation. The forged token is then sent in the HTTP Authorization header as a bearer token.

The issue is not algorithm confusion or an unsigned token: the implementation pins HS256. The weakness is the guessable signing secret, which allows an attacker holding a valid token to recover the key offline and produce tokens with altered claims.

4. ACCESS THE ADMIN CONSOLE AND REVIEW THE ROSTER

With a token whose verified role is `admin`, the admin API is accessible. The admin overview returns a deliberately misleading flag. The implementation explicitly marks this as a fake flag and includes a note directing the user to investigate employee records further.

The normal administrator employee roster excludes archived records (`archived=0` is applied in the roster query). The seeded target account, `bay_harbour_butcher`, is both hidden and archived, so it does not appear in that default list.

5. USE ADVANCED RECORDS SEARCH TO DISCOVER THE ARCHIVED EMPLOYEE

The administrator-only Advanced Records Search endpoint accepts a query parameter and passes it to `search_employees_unsafe()`. The implementation interpolates the query text directly into SQL rather than binding it as a parameter. This is the intended SQL injection.

The search's ordinary query is limited to non-archived records, but the injection can alter the query and use a UNION query to return information from the users table. The intended discovery is the archived target account, `bay_harbour_butcher`, whose seeded record has ID 5 in the supplied database initialization sequence.

The source verification script includes an example UNION-based query to discover the account. Because the search endpoint returns the selected columns as JSON, the injected query can make the archived record appear in the search results despite its absence from the default roster.

6. EXTRACT THE TARGET'S ATTACHED FILES THROUGH THE SEARCH

The intended path in the supplied verification script uses further UNION queries through the same vulnerable search to retrieve the employee_files table contents associated with user ID 5. First, it retrieves file metadata to identify the attachments. Then it retrieves the base64 content of the `doakes.jpg` attachment and saves that data as a JPEG locally.

The file-storage implementation stores binary content as base64 text. The normal file-download helper decodes that content before serving a binary response; in the SQL-injection extraction path, the content can be returned as a JSON field and decoded by the client instead.

The source archive's verification script illustrates these extraction stages, but the complete request sequence was not executed against a live container during this inspection.

7. INSPECT JPEG METADATA

The recovered `doakes.jpg` is a valid JPEG. The flag is stored in its EXIF ImageDescription tag (tag 0x010E). EXIF metadata is not necessarily visible when viewing the image normally; metadata inspection tools can display it.

The supplied image was inspected locally using Pillow's EXIF reader. The ImageDescription value in the archive's image is:

Evidence log ref 4066-B. CTF{70n19h7'5_7h3_n19h7}

The flag in that image is therefore:

CTF{70n19h7'5_7h3_n19h7}

8. FLAG

Flag recovered from the supplied `doakes.jpg` asset:

CTF{70n19h7'5_7h3_n19h7}

This is the flag verified from the archive's image metadata. It does not match the separate flag string supplied in the task prompt (`L3m0n{ea333fab2ac20145a0f62240b4b1e7e1}`), which was not found in the inspected image or source configuration and therefore cannot be verified against this archive.
