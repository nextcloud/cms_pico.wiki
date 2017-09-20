### Apache configuration

The complete URL of a website is https://cloud.example.com/apps/cms_pico/pico/keyword/.  
In the Admin Settings page, you have access to some configurations for your Apache to makes the URL looks like: https://cloud.example.com/sites/keyword/

![Apache configuration](/nextcloud/cms_pico/raw/master/screenshots/apache.png)

- Using **MOD_PROXY** allow the full browsing experience to stays on **/sites/keyword**. Viewer will keep seeing this URL in his browser while navigating on any page of the website: **/sites/keyword/?sub/page**

- Using **MOD_REWRITE** will only be used to open the first page of the website. Viewer will be quickly redirected to **/apps/cms_pico/pico/keyword**.

### Customizing

Before customizing your Pico CMS, please read this [page about security factors regarding hosting website on your cloud](/nextcloud/cms_pico/wiki/Security).


![Customizing](/nextcloud/cms_pico/raw/master/screenshots/custom.png)

