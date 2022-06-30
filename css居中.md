## 水平居中元素：通用方法，元素的宽高未知
### 方式一：CSS3 transform
```
.parent {
   position: relative;
 }
.child {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
 }
```
### 方式二：Flex 布局
```
.parent {
   display: flex;
   justify-content: center;
 }
适用于子元素为浮动，绝对定位，内联元素，均可水平居中。
```
- 居中的元素为常规文档流中的内联元素(display: inline) 常见的内联元素有：span, a, img, input, label 等等 .parent { text-align: center; }

  此方法同样适用于 display: inline-block 的元素。

- 居中的元素为常规文档流中的块元素(display: block) 常见的块元素：div, h1~h6, table, p, ul, li 等等

## 垂直居中元素：
- 通用方法，元素的宽高未知
### 方式一：CSS3 transform
```
.parent {
   position: relative;
}
.child {
   position: absolute;
   top: 50%;
   transform: translateY(-50%);
}
```
### 方式二：Flex 布局
```
.parent {
    display: flex;
    align-items: center;
}
```