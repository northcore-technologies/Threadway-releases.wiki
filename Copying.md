# Copying

![A copy with eight threads](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/copy.png)

The status shows the amount, the speed, the time left and what each thread does. Several jobs wait in line, and each can be cancelled.

## Threads

- Between the computer's own disks, 75 % of the logical processors are used, but at most 8 threads. To and from network folders, 75 % is used without that limit.
- Files of at least 256 MB between two different SSDs are shared between the threads, so one large file is also copied with many. More than 8 are seldom faster there, because the disk sets the pace.
- You can choose a number of your own in the settings.

## How your files are protected

- **Nothing is overwritten without a question.** You choose to replace, skip or keep both.
- **Every file is checked** for size and modified time after copying. The content is not compared.
- **A move deletes the original last**, when the copy has been checked, and not at all if you cancel.
- **Files that replace others, and files of at least 1 MB,** have a temporary name until they are complete, so the old file is there until the last moment.
- **After a network error** each file is tried once more.
- **What did not work** is shown in a list when the job is done.

Junctions and symbolic links are never followed. They are not copied, but are shown in the list.

## Deleting

Delete sends files to the Recycle Bin, and Shift+Delete deletes them for good after a question. Threadway also asks when something cannot go to the Recycle Bin.

## Long paths

![A long path](https://github.com/northcore-technologies/Threadway-releases/raw/main/images/long-path.png)

| Feature | Works up to |
| --- | --- |
| Browse, search, rename, copy, move and delete for good | Tested to 29,952 characters |
| Recycle Bin | About 2,400 characters |
| Open files in other programs | 259 characters, because of the other programs |
| Open in Terminal | 256 characters |

Threadway tells you when a path is too long for something.
