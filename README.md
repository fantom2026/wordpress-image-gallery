Wordpress template for adding videos to a gallery by adding the custom field into the saved page. 
Depends ffmpeg magick ubuntu 22.04 or above 
Upload the image-grid-custom-field.phpfile in your current themes folder /home/mysite/wp-content/themes/mytheme/image-grid-custom-field.php
chown the file www-data:www data Create a symbolic link in wp-content to the folder first ln -s /home/myfolder/ myfolder 
Create a new page in wordpress select from the drop down the template and save the page 
Then add the path to the page you created from the template via the Add New Custom Field: field is called: image_folder Value = /home/mysite/wp-content/myfolder
Ensure the folder called myfolder has images and videos inside. save the page and now view it you have a image gallery made that is fully browsable.
