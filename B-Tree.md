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

## 附录

[百度百科-B树](https://baike.baidu.com/item/B%E6%A0%91/5411672?fr=aladdin)