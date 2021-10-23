数学和信息科学报告第20号数学和信息科学实验室波音科学研究实验室1970年7月

# Introduction

1970年，R.Bayer和E.mccreight发表论文[《Organization and Maintenance of Large Ordered Indices》](https://infolab.usc.edu/csci585/Spring2010/den_ar/indexing.pdf)提出了一种新的数据结构来维护大型索引，这种数据结构被称为B-Tree（B树或B-树、B_树），是一种适用于外查找的树，并且是一种平衡的多叉树。

其论文摘要如下：
> ABSTRACT 
> 
> Organization and maintenance of an index for a dynamic random access file is considered. It is assumed that the index must be kept on some pseudo random access backup store like a disc or a drum. The index organization described allows retrieval, insertion, and deletion of keys in time proportional to lOgkl where I is the size of the index and k is a device dependent natural number such that the performance of the scheme becomes near optimal. Storage utilization is at least 50% but generally much higher. The pages of the index are organized in a special data-structure, so-called B-trees. The scheme is analyzed, performance bounds are obtained, and a near optimal k is computed. Experiments have been performed with indices up to i00,000 keys. An index of size 15,000 (i00,000) can be maintained with an average of 9 (at least 4) transactions per second on an IBM 360/44 with a 2311 disc. 
> 
> Key Words and Phrases: Data structures, random access files, dynamic index maintenance, key insertion, key deletion, key retrieval, paging, information retrieval.
> 
> CR Categories: 3.70, 3.73, 3.74. 
>
> 译文
> 考虑组织和维护动态随机访问文件的索引， 假设索引必须保存在某些伪随机访问备份存储中，如光盘
https://blog.csdn.net/jimo_lonely/article/details/82716142


> B-Trees
> 
> Def. 2.1: Let h >= 0 be an integer, k a natural number. A directed tree T is in the class T(k,h) of *B-trees* if T is either empty (h=0) or has the following properties:
> 
> 1. Each path from the root to any leaf has the same length h, also called the *height* of T, i.e., h = number of nodes in path.
> 2. Each node except the root and the leaves has at least k + 1 sons. The root is a leaf or has at least two sons.
> 3. Each node has at most 2k + 1 sons. 

对于大部分算法而言，都是默认运算的数据存储在主存当中，可是如果数据更多但主存却装不下，那么就意味着必须将数据结构放到磁盘上。此时，大O模型不在适用，导致游戏规则发生了变化。

问题在于，大O分析假定所有操作的耗时都是相等。然而，当涉及磁盘I/O时，这种假设就不合适了。例如，一台500-MIPS的机器可能每秒执行5亿条指令。这个速度听起来相当快，这是因为速度主要依赖于电的特性。但相对于i7,i9等CPU而言，这个速度又相当的慢。不管怎样，这个速度听起来还不错。另一方面，磁盘（机械硬盘）操作是机械运行，它的速度主要依赖于转动磁盘和移动磁头的时间，许多磁盘以7200 RPM旋转，即1分钟7200转。因此1转占用1/120秒，或8.3毫秒。即使是固态硬盘，速度也就能达到机械硬盘3~5倍的样子，与处理器的速度比起来，仍然是天差地别。平均可以认为磁盘转到一半的时候发现我们要寻找的信息。但这又被移动磁盘磁头的时间所抵消，因此我们得到的访问时间是8.3.毫秒（这是非常宽松的估计，9~11毫秒的访问时间更为普遍。因此，每秒大约可以进行120次磁盘访问。若不和处理器的速度比较，那么这听起来还是相当不错的。可是考虑处理器的速度，5亿条指令的花费相当于120次磁盘访问，换句话说，一次磁盘访问的价值大约是40万条指令。当然，这里的每一个数据都是粗略计算，不过相对速度还是相当清楚的：磁盘的访问代价太高了。不仅如此，处理器的速度还在以比磁盘速度快得多的速度增长（增长相当快的是磁盘容量的大小）。因此，为了节省一次磁盘访问，我们愿意进行大量的计算。几乎在所有的情况下，控制运行时间的都是磁盘访问的次数。于是，如果把磁盘访问的次数减少一半，那么运行时间也将减半。

为了解决这个问题，就需要一种算法，虽然会进行大量的计算，但是却能减少磁盘的访问次数。而B树就是为此而生。

## 附录

[百度百科-B树](https://baike.baidu.com/item/B%E6%A0%91/5411672?fr=aladdin)