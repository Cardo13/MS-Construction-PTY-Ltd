
MS Construction Solutions - Website Package
------------------------------------------

Files generated:
- index.html, about.html, services.html, portfolio.html, contact.html, landing.html
- css/styles.css
- js/script.js
- send_invoice.php (PHP backend using PHPMailer if available)
- logo/ms-logo.png (placeholder)
- images/* (placeholders)

Installation notes:
1. Upload the entire folder to your web hosting (public_html or similar).
2. Replace placeholder images in /images and logo files in /logo with real assets.
3. Configure SMTP in send_invoice.php:
   - Set $smtpUser to your SMTP email (Gmail recommended) and $smtpPass to an App Password.
   - If using Gmail, create an App Password at https://myaccount.google.com/apppasswords and use that here.
4. PHPMailer support (recommended):
   - Install PHPMailer via Composer on your host: `composer require phpmailer/phpmailer`
   - Ensure vendor/autoload.php is present. The script will auto-detect and use PHPMailer.
5. File uploads:
   - PHP script accepts attachments; ensure your host allows uploads and file uploads are enabled.
6. Permissions:
   - Ensure files are readable by the webserver. Do NOT store SMTP credentials in a publicly readable repo.
7. Testing:
   - Test the form and check the destination inbox. If emails go to spam, verify SMTP credentials and sender settings.

If you want, I can also: provide a ready-to-use SVG logo, generate optimized images, or create the PHPMailer composer package for you.
