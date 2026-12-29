# BookPine for KOReader

Read in KOReader and let [BookPine](https://www.bookpine.com) keep your reading log. Your progress, reading time, highlights and ratings go from your e-reader to your BookPine account.

## What you can do

- **Track your reading.** Each time you read, BookPine gets the pages, date and time spent.
- **Read offline.** Everything is saved on your device and sent when you are back online.
- **Keep your shelves up to date.** Books move to Currently Reading when you start and to Read when you finish.
- **Import past reading.** Add books you read before, with their dates, from KOReader's reading statistics.
- **Send highlights and notes**, whenever you like or each time you close the book.
- **Rate and review.** Send your KOReader stars and review. You choose if a new review is private or public.
- **Use your own page count**, if your edition is longer or shorter than the one on BookPine.

## Install

You need KOReader and a BookPine account.

1. Download `bookpine.koplugin.zip` from the [latest release](../../releases/latest) and extract it.
2. Copy the `bookpine.koplugin` folder into KOReader's `plugins` folder:

   | Device  | Folder                   |
   | ------- | ------------------------ |
   | Kobo    | `.adds/koreader/plugins` |
   | Kindle  | `koreader/plugins`       |
   | Android | `koreader/plugins`       |

3. Restart KOReader.

## Connect your account

1. In KOReader, open the **Tools** menu and choose **BookPine > Connect to BookPine**.
2. Scan the QR code with your phone, or open the address shown.
3. Check that the code is the same on both screens, then authorize.

You never type your password on your e-reader.

## Link a book

1. Open the book in KOReader.
2. Choose **BookPine > Link this book** and pick the right one.

Your progress is sent when you close the book. To send it sooner, tap **Sync now**.

To change the link later, use **Link to another book** or **Unlink this book**. What is already on BookPine stays there.

## Good to know

- **Finishing a book:** mark it as finished in KOReader. Reaching the last page is not enough.
- **Reading a book again:** choose **Add reading log** to start a new one.
- **Rating a book:** give it stars in KOReader's **Book status** first, then choose **Rate and review**.
- **Jumping around:** looking something up further on in the book does not change your progress.
- **Highlights:** they need at least 10 characters.
- **One way only:** changes you make on BookPine are not copied back to KOReader.

## Something not working?

- **BookPine is not in the menu:** check that `plugins/bookpine.koplugin/main.lua` exists, then restart KOReader. It must also be ticked under **Tools > More tools > Plugin management**.
- **"Needs attention" in the BookPine menu:** tap it to see what is wrong and what to do.
- **Progress is not sent:** check your Wi-Fi, then choose **Sync now**. If BookPine says a permission is missing, disconnect and connect again.
- **Wrong dates or times:** check the clock on your device.

## Your privacy

The plugin only talks to BookPine and only gets the access you approve. Your sign-in stays on your device, in KOReader's `settings/bookpine` folder. Keep that folder private. Lost your device? Remove its access on BookPine under **My Account > Connected Apps**.

## License

[MIT](LICENSE)
