https://www.cnblogs.com/codebear/p/13446015.html

https://blog.csdn.net/weixin_42419762/article/details/103835322

https://cloud.tencent.com/developer/article/1666793

https://www.cnblogs.com/virgosnail/p/9542470.html

byte的取值范围为-128~127，占用1个字节（-2的7次方到2的7次方-1）

short的取值范围为-32768~32767，占用2个字节（-2的15次方到2的15次方-1）

int的取值范围为（-2147483648~2147483647），占用4个字节（-2的31次方到2的31次方-1）

long的取值范围为（-9223372036854774808~9223372036854774807），占用8个字节（-2的63次方到2的63次方-1）。


3.ziplist与linkedlist对比
1.ziplist与双端linkedlist非常相似，但是在存储数据时没有使用指针
2.双端linkedlist 中的每个节点有3个指针，前向指针，后向指针，数据指针。
在64位系统中指针要占据8字节的内存，对于小对象列表来说，效率很低。
ziplist中Entry之间没有指针，而是使用数组，节省空间。
3.ziplist是CPU和内存妥协的产物，ziplist有效的节省内存，但是会比linkedlist消耗CPU,ziplist插入新的元素需要重新分配内存。
所以redis在小对象时才使用ziplist

```
ziplist {
    uint32_t zlbytes;
    uint32_t zltail;
    uint16_t zllen;
    uint8_t zlend;
    entry entry[zllen];
}
```
## 简介

ziplist是一种特殊编码的双链表，它的内存利用率非常高。它同时存储字符串和整数值，其中整数被编码为实际整数，而不是一系列字符。它允许在O(1)时间内在列表的任意一侧进行推入和弹出操作。但是，因为每个操作都需要重新分配ziplist所使用的内存，所以实际的复杂性与ziplist所使用的内存数量有关。

ziplist是一个以时间换空间的算法，随着空间越大，所消耗的时间也就越多，因此，为了找到时间与空间的之间的平衡，注定了ziplist不能存储大数据。

> The ziplist is a specially encoded dually linked list that is designed to be very memory efficient. It stores both strings and integer values, where integers are encoded as actual integers instead of a series of characters. It allows push and pop operations on either side of the list in O(1) time. However, because every operation requires a reallocation of the memory used by the ziplist, the actual complexity is related to the amount of memory used by the ziplist.


## ziplist总体布局

ziplist的总体布局如下图所示：


```
<zlbytes> <zltail> <zllen> <entry> <entry> ... <entry> <zlend>
```

NOTE: all fields are stored in little endian, if not specified otherwise.

- zlbytes：zlbytes是一个无符号整数，类型为`uint32_t`，占4个字节。zlbytes用于保存ziplist所占用的字节数，包括zlbytes字段本身所占用的4个字节。
- zltail：
- zllen：
- entry：
- zlend：


<uint32_t zlbytes> 是一个无符号整数，用于保存ziplist所占用的字节数，包括zbytes字段本身的四个字节。这个值需要存储，以便能够调整整个结构的大小，而不需要首先遍历它。

> <uint32_t zlbytes> is an unsigned integer to hold the number of bytes that the ziplist occupies, including the four bytes of the zlbytes field itself. This value needs to be stored to be able to resize the entire structure without the need to traverse it first.
> 

<uint32_t zltail> 是列表中最后一项的偏移量。这允许在列表的远端执行弹出操作，而不需要进行完整遍历。

> <uint32_t zltail> is the offset to the last entry in the list. This allows a pop operation on the far side of the list without the need for full traversal.

<uint16_t zllen>为条目数。当有超过2^16-2项时，这个值被设置为2^16-1，我们需要遍历整个列表来知道它包含了多少项。

> <uint16_t zllen> is the number of entries. When there are more than 2^16-2 entries, this value is set to 2^16-1 and we need to traverse the entire list to know how many items it holds.

<uint8_t zlend>是表示ziplist结束的特殊条目。被编码为等于255的单个字节。没有其他正常的条目以设置为255的字节开始。

> <uint8_t zlend> is a special entry representing the end of the ziplist. Is encoded as a single byte equal to 255. No other normal entry starts with a byte set to the value of 255.






## ziplist entries

ziplist中的每个条目都以包含两段信息的元数据作为前缀。首先，存储前一个条目的长度，以便能够从后到前遍历列表。其次，提供了条目编码。它表示条目类型、整数或字符串，如果是字符串，它还表示字符串有效负载的长度。一个完整的条目是这样存储的：

> Every entry in the ziplist is prefixed by metadata that contains two pieces of information. First, the length of the previous entry is stored to be able to traverse the list from back to front. Second, the entry encoding is provided. It represents the entry type, integer or string, and in the case of strings it also represents the length of the string payload. So a complete entry is stored like this:

```
<prevlen> <encoding> <entry-data>
```

- prevlen：前一个Entry的长度，便于能够从后到前遍历列表。
- encoding：表示条目的类型——整数或字符串。如果是字符串，它还标识字符串有效负载长度。

有时编码表示条目本身，就像我们后面会看到的小整数。在这种情况下，<entry-data>部分丢失了，我们可以：

> Sometimes the encoding represents the entry itself, like for small integers as we'll see later. In such a case the <entry-data> part is missing, and we could have just:

```
<prevlen> <encoding>
```

### prevlen 

前一个条目<prevlen>的长度以以下方式编码:如果这个长度小于254字节，它只会消耗一个表示长度的无符号8位整数的字节。当长度大于等于254时，它将消耗5个字节。第一个字节设置为254 (FE)，表示后面有一个更大的值。剩下的4个字节将前一个条目的长度作为值。

> The length of the previous entry, <prevlen>, is encoded in the following way: If this length is smaller than 254 bytes, it will only consume a single byte representing the length as an unsigned 8 bit integer. When the length is greater than or equal to 254, it will consume 5 bytes. The first byte is set to 254 (FE) to indicate a larger value is following. The remaining 4 bytes take the length of the previous entry as value.

So practically an entry is encoded in the following way:
所以实际上一个条目是按以下方式编码的

<prevlen from 0 to 253> <encoding> <entry>

Or alternatively if the previous entry length is greater than 253 bytes the following encoding is used:
或者，如果前一个条目长度大于253字节，则使用以下编码

0xFE <4 bytes unsigned little endian prevlen> <encoding> <entry>

### encoding

条目的编码字段取决于条目的内容。当条目是一个字符串时，编码的第一个字节的前2位将保存用于存储字符串长度的编码类型，后面是字符串的实际长度。当表项为整数时，前2位均设为1。下面的2位用来指定在这个头文件之后存储什么样的整数。下面是对不同类型和编码的概述。第一个字节总是足以确定条目的类型。

> The encoding field of the entry depends on the content of the entry. When the entry is a string, the first 2 bits of the encoding first byte will hold the type of encoding used to store the length of the string, followed by the actual length of the string. When the entry is an integer the first 2 bits are both set to 1. The following 2 bits are used to specify what kind of integer will be stored after this header. An overview of the different types and encodings is as follows. The first byte is always enough to determine the kind of entry.

Entry的encoding字段取决于entry的内容。

- 当entry是一个字符串时，encoding的第一个字节的前2位将保存用于存储字符串长度的编码类型，后面是字符串的实际长度。
- 当entry是一个整数时，encoding前2位均设为1。





- |00pppppp| - 1 byte

  String value with length less than or equal to 63 bytes (6 bits). 长度小于或等于63字节(6位)的字符串值。

  "pppppp" represents the unsigned 6 bit length. "pppppp"表示无符号的6位长度。

- |01pppppp|qqqqqqqq| - 2 bytes

   String value with length less than or equal to 16383 bytes (14 bits). 长度小于或等于16383字节(14位)的字符串值

   IMPORTANT: The 14 bit number is stored in big endian. Important：这个14位的数字是存储在大端。

- |10000000|qqqqqqqq|rrrrrrrr|ssssssss|tttttttt| - 5 bytes

  String value with length greater than or equal to 16384 bytes. 长度大于或等于16384字节的字符串值。

  Only the 4 bytes following the first byte represents the length up to 2^32-1. The 6 lower bits of the first byte are not used and are set to zero. 只有第一个字节后面的4个字节表示长度为2^32-1。第一个字节的6个低位没有被使用，被设置为零。

   IMPORTANT: The 32 bit number is stored in big endian. Important：这个32位的数字是存储在大端。

- |11000000| - 3 bytes

  Integer encoded as int16_t (2 bytes). 编码为int16_t的整数(2字节)。 

- |11010000| - 5 bytes

  Integer encoded as int32_t (4 bytes). 编码为int32_t的整数(4字节)。

- |11100000| - 9 bytes

  Integer encoded as int64_t (8 bytes). 编码为int64_t的整数(8字节)。

- |11110000| - 4 bytes

  Integer encoded as 24 bit signed (3 bytes). 编码为24位带符号的整数(3字节)。

- |11111110| - 2 bytes

  Integer encoded as 8 bit signed (1 byte). 编码为8位带符号的整数(1字节)。

- |1111xxxx| - (with xxxx between 0001 and 1101) immediate 4 bit integer. (XXXX在0001和1101之间)立即4位整数。

  Unsigned integer from 0 to 12. The encoded value is actually from 1 to 13 because 0000 and 1111 can not be used, so 1 should be subtracted from the encoded 4 bit value to obtain the right value. 0到12之间的无符号整数。因为0000和1111不能使用，所以编码的值实际上是1到13，所以需要在编码的4位值中减去1才能得到正确的值。

- |11111111| - End of ziplist special entry. ziplist特殊条目结束。

与ziplist头文件类似，所有整数都以小端字节顺序表示，即使在大端字节系统中编译此代码也是如此。

> Like for the ziplist header, all the integers are represented in little endian byte order, even when this code is compiled in big endian systems.

## 实际的ziplist例子

下面的ziplist包含两个元素，分别表示字符串“2”和“5”。它由15个字节组成，我们可以直观地将其分成几个部分：

> The following is a ziplist containing the two elements representing the strings "2" and "5". It is composed of 15 bytes, that we visually split into sections:

```
[0f 00 00 00] [0c 00 00 00] [02 00] [00 f3] [02 f6] [ff]
      |             |          |       |       |     |
   zlbytes        zltail    entries   "2"     "5"   end
```

前4个字节表示数字15，这是整个ziplist组成的字节数。第二个4字节是找到最后一个ziplist条目的偏移量，即12，事实上，最后一个条目，即“5”，在ziplist内部的偏移量为12。接下来的16位整数表示ziplist中的元素数，它的值是2，因为里面只有两个元素。最后，“00 f3”是代表数字2的第一个条目。它由前面的条目长度组成，它是零，因为这是我们的第一个条目，字节F3对应于编码|1111xxxx|， xxxx在0001和1101之间。我们需要删除“F”高阶位1111，并从“3”中减去1，因此入口值为“2”。下一个条目的prevlen为02，因为第一个条目正好由两个字节组成。条目本身F6的编码方式与第一个条目完全相同，并且6-1 = 5，因此条目的值是5。最后，特殊的输入FF标志着ziplist的结束。

> The first 4 bytes represent the number 15, that is the number of bytes the whole ziplist is composed of. The second 4 bytes are the offset at which the last ziplist entry is found, that is 12, in fact thelast entry, that is "5", is at offset 12 inside the ziplist. The next 16 bit integer represents the number of elements inside the ziplist, its value is 2 since there are just two elements inside. Finally "00 f3" is the first entry representing the number 2. It is composed of the previous entry length, which is zero because this is our first entry, and the byte F3 which corresponds to the encoding |1111xxxx| with xxxx between 0001 and 1101. We need to remove the "F" higher order bits 1111, and subtract 1 from the "3", so the entry value is "2". The next entry has a prevlen of 02, since the first entry is composed of exactly two bytes. The entry itself, F6, is encoded exactly like the first entry, and 6-1 = 5, so the value of the entry is 5. Finally the special entry FF signals the end of the ziplist.

在上面的字符串中添加值为“Hello World”的另一个元素可以让我们展示ziplist如何编码小字符串。我们只显示入口本身的十六进制转储。想象上面ziplist中存储“5”的条目后面的字节。

> Adding another element to the above string with the value "Hello World" allows us to show how the ziplist encodes small strings. We'll just show the hex dump of the entry itself. Imagine the bytes as following the entry that stores "5" in the ziplist above:

```
[02] [0b] [48 65 6c 6c 6f 20 57 6f 72 6c 64]
```

第一个字节02是前一个条目的长度。下一个字节表示模式|00pppppp|中的编码，这意味着条目是一个长度<pppppp>的字符串，因此0B意味着后面跟着一个11字节的字符串。从第三字节(48)到

> The first byte, 02, is the length of the previous entry. The next byte represents the encoding in the pattern |00pppppp| that means that the entry is a string of length <pppppp>, so 0B means that an 11 bytes string follows. From the third byte (48) to the last (64) there are just the ASCII characters for "Hello World".

## Appendix

### ziplist源码

https://github.com/redis/redis/blob/unstable/src/ziplist.c

### 大端与小端模式

### 无符号有符号