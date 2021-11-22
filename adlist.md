# adlist

[TOC]

## 简介

`Adlist`是Redis中所实现的双端链表，对其的描述是“**一个通用的双链表实现**”。注意“通用”这个关键字，`adlist`是标准的双端链表实现，它的存在并不针对特定的数据结构和功能，你可以认为它是一个基础类库，就像高级编程语言的基础类库一样，例如Java的`LinkedList`等。哪里需要使哪里。

## 总体布局

![](images/adlist.png)

## 源码分析

### 链表结构

**节点**

```c
typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;
```

- `*prev` : 指向前一个节点的指针。
- `*next` : 指向后一个节点的指针。
- `*value` : 指针值的指针。

**链表**

```c
typedef struct list {
    listNode *head;
    listNode *tail;
    void *(*dup)(void *ptr);
    void (*free)(void *ptr);
    int (*match)(void *ptr, void *key);
    unsigned long len;
} list;
```

- `*head` : 指向头节点的指针。
- `*tail` : 指向尾节点的指针。

- `*dup` : 自定义`value`的拷贝函数。如果不设置，则默认策略是原始链表和复制链表共享同一个value数据域。
- `*free` : 自定义`value`的free操作。
- `*match` : 自定义`value`的匹配器，用于比较两个`value`是否相等。如果没有，则默认比较两个指针的值。
- `len` : 链表的长度。获取时间复杂度O(1)。

### 创建链表

创建一个新的链表。可以使用`listRelease()`函数释放创建的链表。但在调用`listRelease()`函数之前，用户需要释放每个节点的私有值（value），或者使用`listSetFreeMethod`宏定义设置一个`free`方法。

如果创建产生错误，将返回`NULL`。否则返回指向新链表的指针。

```c
list *listCreate(void)
{
    struct list *list;
    if ((list = zmalloc(sizeof(*list))) == NULL)
        return NULL;
    list->head = list->tail = NULL;
    list->len = 0;
    list->dup = NULL;
    list->free = NULL;
    list->match = NULL;
    return list;
}
```

### 添加元素

添加一个新的节点到链表头部。参数`*value`指针指向所要添加的元素。

如果添加元素错误，将返回`NULL`，并且不执行任何操作（即链表保持不变）。如果添加成功，将返回传递给函数的`*list`指针。

```c
list *listAddNodeHead(list *list, void *value)
{
    listNode *node;

    if ((node = zmalloc(sizeof(*node))) == NULL)
        return NULL;
    node->value = value;
    if (list->len == 0) {
        list->head = list->tail = node;
        node->prev = node->next = NULL;
    } else {
        node->prev = NULL;
        node->next = list->head;
        list->head->prev = node;
        list->head = node;
    }
    list->len++;
    return list;
}
```

> 添加元素的函数有三个，这里仅仅列举了`listAddNodeHead`。其他函数如下：
>
> ```c
> list *listAddNodeHead(list *list, void *value);
> list *listAddNodeTail(list *list, void *value);
> list *listInsertNode(list *list, listNode *old_node, void *value, int after);
> ```

### 删除元素

从指定的链表中删除指定的节点。其被删除节点的私有值（value）由调用者来释放。这个函数不会失败。

```c
void listDelNode(list *list, listNode *node)
{
    if (node->prev)
        node->prev->next = node->next;
    else
        list->head = node->next;
    if (node->next)
        node->next->prev = node->prev;
    else
        list->tail = node->prev;
    /* 如果有自定义的free方法，则调用自定义的free方式释放value。 */
    if (list->free) list->free(node->value);
    zfree(node);
    list->len--;
}
```

### 查找元素

在链表中查找与给定`*key`匹配的节点。使用`listSetMatchMethod()`宏定义设置list的`match`方法执行匹配。如果没有设置`match`方法，则每个节点的`*value`指针将直接与`*key`指针进行比较。时间复杂度O(n)。

查找成功时，返回第一个与`*key`匹配节点的指针（搜索从头部开始）。如果查找失败，即不存在匹配的节点，则返回`NULL`。

```c
listNode *listSearchKey(list *list, void *key)
{
    listIter iter;
    listNode *node;
	/* 创建一个迭代器。 */
    listRewind(list, &iter);
    /* 从head开始迭代每一个元素。 */
    while((node = listNext(&iter)) != NULL) {
        /* 如果有私有的匹配器，则用私有的匹配器进行比较。 */
        if (list->match) {
            if (list->match(node->value, key)) {
                return node;
            }
        } else {
            /* 没有私有的匹配器，直接比较两个指针的值。 */
            if (key == node->value) {
                return node;
            }
        }
    }
    return NULL;
}
```

### 释放链表

释放整个链表。首先调用`listEmpty()`函数在不破坏链表本身的情况下，从链表中删除所有元素。然后调用`zfree`函数释放链表。这个函数不会失败。

```c
void listRelease(list *list)
{
    listEmpty(list);
    zfree(list);
}

void listEmpty(list *list)
{
    unsigned long len;
    listNode *current, *next;

    current = list->head;
    len = list->len;
    /* 迭代链表中每一个元素。 */
    while(len--) {
        next = current->next;
        /* 如果有自定义的free方法，则调用自定义的free方式释放value。*/
        if (list->free) list->free(current->value);
        /* 释放当前节点 */
        zfree(current);
        current = next;
    }
    list->head = list->tail = NULL;
    list->len = 0;
}
```

### 复制链表

复制整个链表。如果内存不足，将返回`NULL`。成功时返回原始链表的副本。用`listSetDupMethod()`宏定义设置`dup`方法，用于复制节点的`value`。否则将使用原始节点的`value`指针作为复制节点`value`指针的值。需要注意，在没有`dup`方法时，原始节点和复制节点共享相同的`value`指针域，因此对于原始节点的`value`的修改将会导致复制节点`value`的变化，反之也是一样。

无论复制成功还是失败，都不会对原始链表产生任何修改。

```c
list *listDup(list *orig)
{
    list *copy;
    listIter iter;
    listNode *node;
	/* 创建一个空链表，用于复制 */
    if ((copy = listCreate()) == NULL)
        return NULL;
    /* 复制自定义dup，free，match */
    copy->dup = orig->dup;
    copy->free = orig->free;
    copy->match = orig->match;
    /* 创建一个原始链表的迭代器 */
    listRewind(orig, &iter);
    /* 迭代每一个节点 */
    while((node = listNext(&iter)) != NULL) {
        void *value;
		/* 如果有自定义的拷贝函数，则使用自定义的拷贝函数拷贝节点value。 */
        if (copy->dup) {
            value = copy->dup(node->value);
            /* 如果复制失败，则释放副本链表，并返回NULL。 */
            if (value == NULL) {
                listRelease(copy);
                return NULL;
            }
        } else {
            /* 直接复制值 */
            value = node->value;
        }
        /* 将value添加到副本链表的尾部。 */
        if (listAddNodeTail(copy, value) == NULL) {
            /* 如果复制成功但是listAddNodeTail失败，释放副本链表，并返回NULL。 */
            if (copy->free) copy->free(value);
            listRelease(copy);
            return NULL;
        }
    }
    return copy;
}
```

### 拼接链表

将链表`*o`中的所有元素追加到链表`*l`的末尾。最后会将链表`*o`置空。

```c
void listJoin(list *l, list *o) {
    if (o->len == 0) return;

    o->head->prev = l->tail;

    if (l->tail)
        l->tail->next = o->head;
    else
        l->head = o->head;

    l->tail = o->tail;
    l->len += o->len;

    /* Setup other as an empty list. */
    o->head = o->tail = NULL;
    o->len = 0;
}
```