<!-- reflexcore-public-wiki-v1:f28dac885d184244f0c46027617bfcc9a3d59dad393274bc405075c8d9c7b7a4 -->
# Chrome and Media Hunter

**[Download Windows Setup with Media Hunter](https://github.com/triple6xseven/ReflexCore/releases/download/v0.7.1-beta.1-windows.34/ReflexCore-Setup-win-x64.exe)** · [SHA-256](https://github.com/triple6xseven/ReflexCore/releases/download/v0.7.1-beta.1-windows.34/SHA256SUMS.txt) · [Add-ons](https://github.com/triple6xseven/ReflexCore/wiki/Downloads-and-Add-ons)

**Media Hunter automatically collects images from a Chrome page while you browse.** Set filters, choose a folder and start a watch. It discovers matching images as they load, queues the downloads and verifies saved files without asking about each image.

**Already using Beta 1 or Preview 6?** Skip the download. Chrome lists Media Hunter under **ReflexCore Local Page**.

1. In Studio, choose **Agent → Set up extension… → Copy extension path**.
2. In Chrome, enter `chrome://extensions` in the address bar. Turn on **Developer mode**, choose **Load unpacked**, paste the path and select the folder. Pin **ReflexCore Local Page**.
3. In Studio, choose **Connect Chrome → Copy pairing code**. Within 60 seconds, open the extension on an ordinary page, paste the private code under **Check this window** and choose **Send window summary**.

When Studio shows the tab count, choose **Review Chrome image**. In the extension, use **Media Hunter → Scan page**, select an image and click **Send selection to Studio**. In Studio, choose **Set up auto collection…**. Pick a preset such as **4K UHD wallpaper** or set dimensions, shape, formats and file size. Approve the site and folder. In Chrome click **Watch this page**.

Keep the page active. In **Agent → Media Hunter queue**, use **Edit filters** to check waiting items again or **Show widget** for progress. Beta 1 supports PNG, JPEG and static WebP. One rule accepts up to 16 distinct direct links from the same origin in 30 minutes. For a single image, choose **Save image…** instead.

Technical source snapshot: [94c93983e177e2b9138d23369a2ee47ef3df5753](https://github.com/triple6xseven/ReflexCore/tree/94c93983e177e2b9138d23369a2ee47ef3df5753).

## Canonical sources

- [docs/CHROME-LOCAL-PAGE.md#check-a-chrome-window-from-studio](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/CHROME-LOCAL-PAGE.md#check-a-chrome-window-from-studio)
- [docs/CHROME-LOCAL-PAGE.md#start-auto-collection](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/CHROME-LOCAL-PAGE.md#start-auto-collection)
- [docs/CHROME-LOCAL-PAGE.md#media-hunter-queue-and-recovery](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/CHROME-LOCAL-PAGE.md#media-hunter-queue-and-recovery)
- [docs/CHROME-LOCAL-PAGE.md#save-one-image-from-chrome](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/CHROME-LOCAL-PAGE.md#save-one-image-from-chrome)
- [docs/CHROME-LOCAL-PAGE.md#find-saved-images-by-subject](https://github.com/triple6xseven/ReflexCore/blob/94c93983e177e2b9138d23369a2ee47ef3df5753/docs/CHROME-LOCAL-PAGE.md#find-saved-images-by-subject)

[Wiki home](https://github.com/triple6xseven/ReflexCore/wiki/Home)
