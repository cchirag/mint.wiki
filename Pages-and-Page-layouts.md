## Pages

Pages are fixed-size blocks of memory. Think of them like pages in a notebook. Each page has a fixed size, and any data written to memory is written to one or more pages.

Now let’s take a step back and look at a computer’s memory. There are two types:

- Persistent (like SSD or HDD)
- Volatile (RAM)

If we want some data to persist even after our program ends or the system restarts, it must be saved in persistent storage. RAM is fast but temporary. The downside with persistent storage is that it's slower. HDDs used to be slow due to their moving parts. SSDs fixed that, but even now, they’re still slower than RAM.

Let’s say we want to read 12 bytes from a file, change them, and save them back.

Here’s what happens:

- The program asks the OS for the data.
- OS first checks something called the **page cache**, which is just a memory area in RAM that stores recently used disk data.
- If it’s already in the page cache, we get it from RAM.
- If not, the OS goes to the disk, loads the page into RAM, and then gives it to the program.
- We change the data. That memory page is marked **dirty**, which means it has been changed but not yet saved to disk.
- At some point, the OS flushes the dirty page to disk. If we want to make sure it’s really saved, we need to tell it explicitly by calling something like `fsync`.

Sounds like a lot, but that’s where **page size** comes into play.

If the OS fetched data one byte at a time, reading 12 bytes would need 12 trips to the disk. That’s bad.

But say the page size is 4 bytes. Then it just needs 3 trips. A little better.

Now, someone might ask, why not just make page size 12 bytes and get all of it in one go? That sounds fine, but there are downsides.

- If the OS loads a large page from disk and only a tiny part of it is used, the rest is wasted. That’s called **internal fragmentation**.
- Every time a page is not in memory, it has to be fetched from disk. The bigger the page, the more time it takes.

So the OS picks a fixed size (usually 4 KB), which is a tradeoff between too many trips and too much wasted space.

Every program then uses this page size when reading or writing data.

---

[Page - computer memory (Wikipedia)](https://en.wikipedia.org/wiki/Page_(computer_memory))

[Paging in OS (Scaler)](https://www.scaler.com/topics/paging-in-os/)

[Computer data storage (Wikipedia)](https://en.wikipedia.org/wiki/Computer_data_storage)

---

## Page layout

Now that we understand what a page is, we need to understand how we can structure a page so that it makes sense to us. Without a structure, a page is just a continuous block of memory with some data in it. It is the work of the user (programmer) to give some meaning to a page.

Consider a page from a book; it generally has 3 sections - header, body, and footer. This is a structure. If the writer decided to jumble these sections on each page of his/her book, readers would be confused and clueless.

Page layouts serve a similar purpose. They give meaning/context to the data that resides in a page. OS does not direct a user on what the layout should be. It is dependent on the program and its purpose.

Let's try to define a page layout for a fictional program that stores 3 numbers - 2 are addends (2 numbers used for addition), and one is the sum of those 2 numbers.
- Size of the page - 4KB (4096 Bytes)
- Size of a single addend - 8B (64-bit integer)
- Size of the sum - 8B (64-bit integer)

With the given information, we can understand that:
- Each entry is 24 bytes in size (8 bytes + 8 bytes + 8 bytes)
- A single page can hold up to 170 entries (4096 bytes / 24 bytes)

But we also might need some metadata for each page - page number. Let's add this to a section called header. So, each header of a page starts at the 0th byte of the page to the 7th byte of the page. This gives us 4088 bytes to write our data, and the data section starts from the 8th byte.

So, the layout looks something like:

| Header (8 bytes)       | Operation 1 (24 bytes)     | Operation 2 (24 bytes)     | Operation 3 (24 bytes)     | Operation 170 (24 bytes)                    |
| ---------------------- | -------------------------- | -------------------------- | -------------------------- | -------------------------------- |
| metadata - page number | addend 1 + added 2 = sum 1 | addend 3 + added 4 = sum 2 | addend 5 + added 6 = sum 3 | addend 339+ addend 340 = sum 170 |