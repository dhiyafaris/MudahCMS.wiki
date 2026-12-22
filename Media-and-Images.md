# Media and images

**Media Library** holds every picture on the site. Upload once and use it anywhere.

![The media library](images/en/media.jpg)

## Upload

1. Open **Media Library**.
2. Click **Choose Image Files** and pick one or more pictures.
3. Click **Upload Now**.

You can also upload while working on a page, post or product. Click **Choose Image**, then **Upload New**.

| Limit | |
| --- | --- |
| File types | JPG, PNG, WebP, GIF |
| Size | 5 MB each |
| At once | 20 files |

Your hosting may have a lower limit. If large files fail but small ones work, raise `upload_max_filesize` and `post_max_size` in cPanel's PHP settings, or make the picture smaller first.

PDF, SVG, video and other files can't be uploaded here. For a PDF, upload it to Google Drive or similar and link to it. For video, use YouTube or Vimeo.

## Good sizes

| Use | Width |
| --- | --- |
| Hero or full-width picture | 2000 pixels |
| Featured image, gallery photo | 1600 pixels |
| Product photo | 1200 pixels, same shape for every product |
| Logo | 400 to 600 pixels, PNG with a clear background |

The site makes smaller copies of each picture and sends phones the right one, so you don't need to make them yourself.

For pictures uploaded before version 1.1.3, a Super Admin can open **System & Backup** and click **Create smaller copies** until none are left.

## Describe your pictures

Under each picture is a box for **Alt Text / Description**. Screen readers read it aloud to people who can't see the picture, and Google uses it too.

Write what's in the picture: "Two people eating breakfast by the window". Pictures without a description are marked **Alt text missing**.

## Use a picture elsewhere

Click **Copy URL** to copy its address.

## Delete a picture

Click **Delete**. If the picture is still being used, you'll see a list of where. **Delete anyway** leaves a broken picture in those places, so replace them first.

Deleted pictures can't be brought back, and they aren't part of the daily backup. A [full backup](Backups-and-Restore) does include them.
