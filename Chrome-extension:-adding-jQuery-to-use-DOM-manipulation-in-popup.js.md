1. added the following script tag in popup.html in <head>. 
>    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.2/jquery.min.js"></script>
2. downloaded an earlier version of manifest.json:
>    "version": "1.0" 
3. added the following line in manifest.json in order to run the script src to utilize jquery:
>    "content_security_policy": "script-src 'self' https://ajax.googleapis.com; object-src 'self'"

