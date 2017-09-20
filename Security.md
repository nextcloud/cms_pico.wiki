### Some security factor you should know when hosting personal websites...

Hosting personal websites on the same domain than your cloud can be tricky if a user finds a way to include scripts in their page.  
To avoid any cross-scripting page, **cms_pico** will clean the content formatted by **Pico** before being used when generating the page. This way the only parts of pages hosted using **cms_pico** that will contains javascript are the Themes page. 

This means that when you add **custom themes** to your setup, you need to be sure that you are not installing **malicious scripts** to your cloud.

Installing a **new plugin** can also be a way to include **malicious code**.
