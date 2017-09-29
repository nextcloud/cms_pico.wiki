### Include static content (images, ...)

You can include any static content in the **assets/** folder at the root of your site. To display this content in your page, just use this syntax:

>     ![Image Title](%base_url%/assets/image.png)



### Private content

You can set a whole site to private, meaning that only cloud-users with access to the files of your site (via Sharing) will be able to visualize the site. 
You can also set a single page of you site as private by adding the **access: private** flag in the header of your template:

>     ---
>     Title: Welcome
>     Description: Pico is a stupidly simple, blazing fast, flat file CMS.
>     access: private
>     ---
