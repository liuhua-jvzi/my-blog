---
title: Html+Css自测练习
date: 2026-11-14
tags: [JavaScript]
order: 2
---

<script setup>
import { reactive, computed, ref, nextTick } from 'vue';

const L = ['A', 'B', 'C', 'D'];

const picked = reactive({});
const visible = reactive({});

function pick(key, letter, multi = false) {
  // 已显示答案后锁定本题，不允许再改
  if (visible[key]) return
  if (multi) {
    const cur = picked[key] || '';
    picked[key] = cur.includes(letter) ? cur.replace(letter, '') : cur + letter
  } else {
    picked[key] = letter
    // 单选/判断题：选完立即显示答案与解析
    visible[key] = true
  }
}

// 多选题：选完后点「核对答案」再判定
function submitMulti(key) {
  if (picked[key]) visible[key] = true
}

// ============ 试卷数据 ============
// 每套：单选6 + 多选2 + 判断4（与考试题型一致）

const papers = [
  {
    id: 'b1',
    name: '基础卷 1',
    single: [
      {
        q: '在HTML中，用于定义网页主体（所有可见内容）的标签是（）。',
        opts: ['<head>', '<title>', '<body>', '<meta>'],
        ans: 'C',
        exp: 'body是网页主体标签，页面所有可见内容都写在这里；head存放标题、样式等配置信息，title显示在浏览器标签页上。'
      },
      {
        q: '下列HTML标签中，属于单标签的是（）。',
        opts: ['<p>', '<img>', '<strong>', '<div>'],
        ans: 'B',
        exp: 'img是单标签，只有开始没有结束；常见的单标签还有br、hr、input、meta、link。p、strong、div均为双标签。'
      },
      {
        q: '在HTML中，用于定义最大号标题的标签是（）。',
        opts: ['<h6>', '<h1>', '<title>', '<big>'],
        ans: 'B',
        exp: 'h1~h6为标题标签，从大到小排列，h1最大；title是网页标题，显示在浏览器标签页上，不是页面正文中的标题。'
      },
      {
        q: '下列关于<div>与<span>标签的说法，正确的是（）。',
        opts: ['div是行内元素，不独占一行', 'span是块级元素，独占一行', 'div独占一行，span由内容决定宽高', 'div与span都必须嵌套使用'],
        ans: 'C',
        exp: 'div是块级容器，独占一行、可设宽高；span是行内容器，不换行、内容决定宽高，常用于选中某段文字单独设置样式。'
      },
      {
        q: '在CSS中，能够使设置了宽度的块级元素自身在父容器内水平居中的写法是（）。',
        opts: ['text-align: center', 'margin: 0 auto', 'padding: 0 auto', 'float: center'],
        ans: 'B',
        exp: 'margin: 0 auto表示左右外边距自动分配，使盒子自身水平居中；text-align: center只能使盒子内部的文字居中；float没有center取值。'
      },
      {
        q: '在CSS中，用于设置文字颜色的属性是（）。',
        opts: ['font-color', 'background-color', 'color', 'text-color'],
        ans: 'C',
        exp: '设置文字颜色用color属性，取值如red、#333、rgb(0,0,0)；background-color设置的是背景颜色，font-color和text-color不是CSS属性。'
      }
    ],
    multi: [
      {
        q: '下列HTML标签中，属于块级元素的有（）。',
        opts: ['div', 'p', 'h1', 'span'],
        ans: 'ABC',
        exp: '块级元素独占一行、可设宽高，如div、p、h1、ul；span是行内元素，不换行、内容决定宽高。'
      },
      {
        q: '下列关于CSS样式三种引入方式的说法，正确的有（）。',
        opts: ['行内式写在标签的style属性中', '内嵌式写在head内的style标签中', '外链式通过link标签引入.css文件', '外链式只能被一个页面使用'],
        ans: 'ABC',
        exp: '外链式恰恰是多个页面共用一套样式的最佳方式；三种方式同等条件下优先级：行内式 > 内嵌式 > 外链式（就近原则）。'
      }
    ],
    judge: [
      {
        q: 'HTML中的所有标签都必须成对出现（开始标签和结束标签）。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: '单标签只有开始没有结束，如br、hr、img、input、meta、link。'
      },
      {
        q: '<title>标签中的内容会显示在浏览器的标签页上。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'title是网页标题，显示在浏览器标签页上，不显示在页面正文中。'
      },
      {
        q: 'class选择器在CSS中使用符号"#"表示。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: 'class选择器用"."表示，如class="text"对应.text；"#"是id选择器的符号。'
      },
      {
        q: '无序列表使用<ul>标签定义，列表项使用<li>标签定义。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '无序用ul、有序用ol，两者列表项都用li。'
      }
    ]
  },
  {
    id: 'b2',
    name: '基础卷 2',
    single: [
      {
        q: '在HTML中，若要使超链接在新窗口中打开，target属性应取值为（）。',
        opts: ['_self', '_blank', '_top', '_new'],
        ans: 'B',
        exp: 'target="_blank"在新窗口打开，默认值_self在当前窗口打开。'
      },
      {
        q: '在HTML中，用于定义段落的标签是（）。',
        opts: ['<p>', '<hr>', '<br>', '<pre>'],
        ans: 'A',
        exp: 'p是段落标签；hr是水平线（单标签），br是换行（单标签）。'
      },
      {
        q: '在网页中插入图片时，使用的标签及其路径属性是（）。',
        opts: ['<img src="图片路径">', '<img url="图片路径">', '<image src="图片路径">', '<pic href="图片路径">'],
        ans: 'A',
        exp: '图片用img标签，src属性指定路径，alt属性写加载失败时的提示文字。'
      },
      {
        q: '下列HTML元素中，属于行内元素的是（）。',
        opts: ['div', 'p', 'span', 'h1'],
        ans: 'C',
        exp: 'span、a、strong是行内元素，不换行、内容决定宽高；div、p、h1是块级元素，独占一行。'
      },
      {
        q: '在CSS中，用于去掉超链接默认下划线的写法是（）。',
        opts: ['text-decoration: underline', 'text-decoration: none', 'text-indent: none', 'border: none'],
        ans: 'B',
        exp: 'text-decoration: none去掉修饰线；underline是添加下划线。这是实际开发中的高频写法。'
      },
      {
        q: '在CSS中，实现段落首行缩进2个字符的正确写法是（）。',
        opts: ['padding: 2em', 'margin: 2em', 'text-indent: 2em', 'line-height: 2em'],
        ans: 'C',
        exp: 'text-indent设置首行缩进，2em表示2个字符宽度；em是相对单位，随字号变化。'
      }
    ],
    multi: [
      {
        q: '下列HTML标签中，与表单相关的有（）。',
        opts: ['<form>', '<textarea>', '<select>', '<p>'],
        ans: 'ABC',
        exp: 'form定义表单，textarea是多行文本域，select是下拉列表；p是段落标签，与表单无关。'
      },
      {
        q: '下列CSS属性中，属于背景属性的有（）。',
        opts: ['background-color', 'background-image', 'background-size', 'border-radius'],
        ans: 'ABC',
        exp: 'border-radius是边框圆角属性，不属于背景属性；背景常用属性还有background-position、background-repeat。'
      }
    ],
    judge: [
      {
        q: '<br>标签的作用是使后面的内容换行显示。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'br是换行标签，属于单标签。'
      },
      {
        q: '有序列表和无序列表的列表项都使用<li>标签定义。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'ul和ol只是外层容器不同，列表项统一用li。'
      },
      {
        q: '<header>、<nav>、<footer>是HTML5新增的语义化标签。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'HTML5语义标签让页面结构更清晰，方便浏览器和搜索引擎理解，有利于SEO。'
      },
      {
        q: 'CSS中，font-size属性用于设置文字的颜色。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: 'font-size设置字体大小；设置文字颜色用color属性。'
      }
    ]
  },
  {
    id: 'b3',
    name: '基础卷 3',
    single: [
      {
        q: '在HTML中，一个页面中一般只应出现一次的标题标签是（）。',
        opts: ['<h1>', '<h6>', '<title>', '<head>'],
        ans: 'A',
        exp: 'h1是最高级别的标题标签，一个页面一般只用一个，有利于SEO。'
      },
      {
        q: '在表单中，用于定义多行文本输入框（如留言框）的标签是（）。',
        opts: ['<input type="text">', '<textarea>', '<select>', '<button>'],
        ans: 'B',
        exp: 'textarea是多行文本域，可以输入多行内容；input type="text"只能单行输入。'
      },
      {
        q: '在CSS中，用于设置文字加粗显示的属性及取值是（）。',
        opts: ['font-style: bold', 'font-weight: bold', 'text-decoration: bold', 'font-size: bold'],
        ans: 'B',
        exp: 'font-weight设置粗细，bold加粗、normal正常；font-style设置斜体（italic）。'
      },
      {
        q: '某元素书写了class="box"，在CSS中选中该元素的写法是（）。',
        opts: ['#box', 'box', '.box', ':box'],
        ans: 'C',
        exp: 'class选择器用点（.）；#是id选择器；直接写box是标签选择器的写法（选中box标签，本例不存在）。'
      },
      {
        q: '在CSS中，用于设置盒子内文本水平居中的属性是（）。',
        opts: ['text-align: center', 'vertical-align: center', 'margin: 0 auto', 'align: center'],
        ans: 'A',
        exp: '文字水平居中用text-align: center；margin: 0 auto是让盒子自身居中，两者是高频易混考点，注意区分。'
      },
      {
        q: '下列关于外部样式表的说法，正确的是（）。',
        opts: ['文件后缀名为.css', '通过<script>标签引入', '只能被一个页面使用', '三种引入方式中优先级最高'],
        ans: 'A',
        exp: '外部样式表通过link标签引入，可被多个页面共用；同等条件下优先级最低（就近原则）。'
      }
    ],
    multi: [
      {
        q: '下列关于HTML表格标签的说法，正确的有（）。',
        opts: ['<table>定义表格', '<tr>定义表格的行', '<td>定义单元格', '<td>定义表头行'],
        ans: 'ABC',
        exp: '表格三件套：table（表格）、tr（行）、td（单元格）；表头单元格用th，默认加粗居中。'
      },
      {
        q: '下列CSS属性中，属于文本属性的有（）。',
        opts: ['color', 'text-align', 'line-height', 'background-size'],
        ans: 'ABC',
        exp: 'color、text-align、line-height、text-indent、text-decoration都是文本属性；background-size属于背景属性。'
      }
    ],
    judge: [
      {
        q: 'CSS中，id选择器的优先级高于class选择器。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '优先级：行内样式 > id选择器（#）> class选择器（.）> 标签选择器。'
      },
      {
        q: '<em>标签用于将文字显示为斜体，并带有强调语义。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'em是斜体强调标签，语义上比i（纯斜体）更推荐使用。'
      },
      {
        q: 'img属于典型的行内元素，不可设置宽高。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: 'img是行内块元素：不独占一行，但可以设置宽高。行内块元素还有input、button。'
      },
      {
        q: '内嵌式CSS样式必须写在<body>标签内部。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: '内嵌式写在head内的style标签中，控制当前一个页面。'
      }
    ]
  },
  {
    id: 'a1',
    name: '进阶卷 1',
    single: [
      {
        q: '下列CSS选择器中，优先级最高的是（）。',
        opts: ['标签选择器', 'class选择器', 'id选择器', '通配符选择器'],
        ans: 'C',
        exp: '优先级从高到低：id选择器 > class选择器 > 标签选择器 > 通配符选择器（*）。'
      },
      {
        q: '后代选择器"p span"的含义是（）。',
        opts: ['p与span共用一套样式', '选中p标签下所有层级的span', '只选中p的直接子元素span', '选中p标签之后的第一个span'],
        ans: 'B',
        exp: '后代选择器以空格分隔，选中p下所有层级的span（含孙子级）；只选直接子元素用子代选择器p > span；共用样式写p, span。'
      },
      {
        q: '当鼠标悬停在元素上时改变其样式，应使用的伪类选择器是（）。',
        opts: [':link', ':visited', ':hover', ':active'],
        ans: 'C',
        exp: ':hover在鼠标悬停时生效、离开后失效；:link匹配未访问的链接，:visited匹配已访问的链接，:active在鼠标按下未松开时生效。'
      },
      {
        q: '在CSS中，position属性取值为absolute时，元素定位的参照物是（）。',
        opts: ['浏览器窗口', '元素自身原来的位置', '最近的有定位的父元素', '页面的正中心'],
        ans: 'C',
        exp: 'absolute（绝对定位）相对最近的有定位的父元素；fixed（固定定位）相对浏览器窗口；relative（相对定位）相对自身原位置。'
      },
      {
        q: 'CSS盒模型中，由内到外的正确顺序是（）。',
        opts: ['内容→内边距→边框→外边距', '内容→边框→内边距→外边距', '内边距→内容→边框→外边距', '内容→内边距→外边距→边框'],
        ans: 'A',
        exp: '盒模型由内到外：content（内容）→ padding（内边距）→ border（边框）→ margin（外边距）。'
      },
      {
        q: '在CSS中，使父容器开启弹性（Flex）布局的正确写法是（）。',
        opts: ['display: flex', 'display: box', 'position: flex', 'float: flex'],
        ans: 'A',
        exp: 'display: flex开启弹性布局，子元素默认在主轴上从左到右排列。'
      }
    ],
    multi: [
      {
        q: '下列position属性取值中，会使元素脱离标准文档流（原位置不再保留）的有（）。',
        opts: ['relative', 'absolute', 'fixed', 'static'],
        ans: 'BC',
        exp: 'absolute和fixed都脱离文档流；relative相对定位不脱离（原位置保留）；static是默认的静态定位。'
      },
      {
        q: '下列关于伪类选择器的说法，正确的有（）。',
        opts: [':hover在鼠标悬停时生效', ':visited匹配已访问过的链接', ':first-child匹配同级中的第一个孩子', ':hover在鼠标离开后仍然生效'],
        ans: 'ABC',
        exp: '伪类选择器选择的是元素的某种状态，鼠标离开后:hover即失效。'
      }
    ],
    judge: [
      {
        q: '子代选择器"p > span"只会选中p标签的直接子元素span，不会选中孙子级元素。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '子代选择器用>连接，只选"亲儿子"；后代选择器用空格，选所有后代。'
      },
      {
        q: '::before伪元素必须配合content属性使用，否则插入的内容不会显示。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '书写格式如 p::before { content: "★"; }，content是必须的。'
      },
      {
        q: '元素设置了position: relative后，其原来的位置不再保留。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: 'relative相对定位相对自身原位置偏移，原位置仍保留；absolute和fixed才脱离文档流。'
      },
      {
        q: '伪类选择器用于选择元素的某一部分，伪元素选择器用于选择元素的状态。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: '说反了：伪类选择的是元素的某种状态（如:hover），伪元素选择的是元素的某一部分或创建虚拟内容（如::before）。'
      }
    ]
  },
  {
    id: 'a2',
    name: '进阶卷 2',
    single: [
      {
        q: '下列关于::after伪元素的说法，正确的是（）。',
        opts: ['在元素内容后面插入内容，需配合content属性', '在元素后面自动插入一个新标签', '只能用于插入图片', '与:hover作用完全相同'],
        ans: 'A',
        exp: '::after在元素内容之后插入虚拟内容，必须配合content属性使用，如 p::after { content: "!" ; }。'
      },
      {
        q: '在CSS中，box-sizing: border-box的作用是（）。',
        opts: ['元素的width/height只包含内容部分', '元素的width/height包含padding和border', '自动为元素添加边框', '清除元素浮动'],
        ans: 'B',
        exp: '默认content-box下加padding和border会把盒子撑大；border-box让设置多大就是多大（宽高已含padding和border），布局更省心。'
      },
      {
        q: '在Flex布局中，用于控制侧轴（交叉轴）对齐方式的属性是（）。',
        opts: ['justify-content', 'align-items', 'flex-direction', 'align'],
        ans: 'B',
        exp: 'align-items控制侧轴对齐（flex-start、center、stretch等）；justify-content控制主轴对齐；flex-direction决定主轴方向。'
      },
      {
        q: '伪类选择器li:nth-child(3)的含义是（）。',
        opts: ['选中父元素下的第3个子元素', '选中倒数第3个子元素', '选中前3个子元素', '选中所有第3代子元素'],
        ans: 'A',
        exp: ':nth-child(n)匹配第n个孩子；括号内写数字，从1开始计数。'
      },
      {
        q: '在弹性布局中，使三个子元素平分父容器剩余空间的正确写法是（）。',
        opts: ['float: 1', 'flex: 1', 'width: 1px', 'margin: auto 1'],
        ans: 'B',
        exp: '子元素设置flex: 1平分父容器剩余空间，常用于等分布局；前提是父元素已设置display: flex。'
      },
      {
        q: 'overflow属性的哪个取值可以隐藏超出盒子的内容（）。',
        opts: ['visible', 'hidden', 'scroll', 'auto'],
        ans: 'B',
        exp: 'hidden隐藏溢出内容；visible默认显示溢出；auto内容溢出时自动出现滚动条；scroll始终有滚动条。'
      }
    ],
    multi: [
      {
        q: '下列CSS选择器的书写格式，正确的有（）。',
        opts: ['a:hover（a标签的悬停状态）', '.box::after（class为box的元素内容后插入）', 'p span（p标签下的后代span）', '#text p span（id为text下p的后代span）'],
        ans: 'ABCD',
        exp: '四种都是合法的选择器组合写法；复杂选择器可以由id选择器、后代选择器、伪类等组合使用。'
      },
      {
        q: '下列关于display属性取值的说法，正确的有（）。',
        opts: ['none隐藏元素且不保留原位置', 'block将元素转为块级元素', 'inline-block将元素转为行内块元素', 'none隐藏后原位置仍保留'],
        ans: 'ABC',
        exp: 'display: none隐藏且不占位置；visibility: hidden才是隐藏但仍占位置，两者是重要考点。'
      }
    ],
    judge: [
      {
        q: 'justify-content属性用于设置Flex布局中子元素在主轴上的对齐方式。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'justify-content管主轴（常用center居中、space-between两端对齐），align-items管侧轴。'
      },
      {
        q: ':link伪类用于匹配鼠标悬停状态下的链接。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: ':link匹配未访问过的链接；鼠标悬停是:hover。'
      },
      {
        q: 'display: none与visibility: hidden都会隐藏元素，且都保留原来的位置。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: 'visibility: hidden隐藏但保留位置；display: none隐藏且不占位置。'
      },
      {
        q: 'position: fixed的元素相对浏览器窗口定位，滚动页面时其位置保持不变。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '固定定位相对浏览器窗口，常用于实现滚动时固定的顶部导航栏。'
      }
    ]
  },
  {
    id: 'a3',
    name: '进阶卷 3',
    single: [
      {
        q: '下列CSS选择器中，优先级最低的是（）。',
        opts: ['id选择器', 'class选择器', '标签选择器', '行内样式'],
        ans: 'C',
        exp: '优先级从高到低：行内样式 > id选择器 > class选择器 > 标签选择器，题目中标签选择器最低。'
      },
      {
        q: '在CSS中，用于选中页面中所有元素的选择器是（）。',
        opts: ['*', '#', '.', ':all'],
        ans: 'A',
        exp: '通配符选择器*选中页面所有标签，常用于 * { margin: 0; padding: 0; } 清除默认样式。'
      },
      {
        q: '下列关于:first-child与:last-child两个伪类的说法，正确的是（）。',
        opts: ['分别匹配同级元素中的第一个和最后一个孩子', '用于匹配元素的第一个和最后一个字符', '只能用于列表标签', '作用与::before、::after相同'],
        ans: 'A',
        exp: ':first-child/:last-child/:nth-child(n)都是结构性伪类，匹配同级元素中第几个孩子。'
      },
      {
        q: '在Flex布局中，欲使子元素在侧轴方向上居中对齐，正确的写法是（）。',
        opts: ['justify-content: center', 'align-items: center', 'text-align: center', 'float: center'],
        ans: 'B',
        exp: '侧轴居中用align-items: center；justify-content: center是主轴居中；两者同时设置即实现水平垂直居中，这是高频考点。'
      },
      {
        q: '在box-sizing默认值content-box下，盒子的实际宽度等于（）。',
        opts: ['width', 'width + 左右padding + 左右border', 'width + 左右margin', 'width + 左右padding'],
        ans: 'B',
        exp: 'content-box下实际宽度 = width + 左右padding + 左右border（不含margin），这也是设置border-box的原因。'
      },
      {
        q: '下列关于:hover伪类的说法，正确的是（）。',
        opts: ['鼠标悬停时生效，移开后失效', '点击一次后永久生效', '只能用于a标签', '属于伪元素选择器'],
        ans: 'A',
        exp: ':hover是伪类选择器，鼠标悬停时生效；虽然最初用于链接，但实际可以用于任何元素。'
      }
    ],
    multi: [
      {
        q: '下列选择器中，属于伪元素选择器的有（）。',
        opts: ['::before', '::after', ':hover', ':first-child'],
        ans: 'AB',
        exp: '::before和::after是伪元素（双冒号，配合content插入虚拟内容）；:hover和:first-child是伪类（单冒号，描述元素状态）。'
      },
      {
        q: '下列关于CSS盒模型的说法，正确的有（）。',
        opts: ['padding是内边距，位于内容与边框之间', 'margin是盒子与盒子之间的距离', 'border用于设置元素的边框', 'padding是盒子与盒子之间的距离'],
        ans: 'ABC',
        exp: '盒子与盒子之间靠margin隔开；padding是边框到内容的距离。D把padding和margin说反了。'
      }
    ],
    judge: [
      {
        q: '::before伪元素的作用是在元素内容的前面插入虚拟内容。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '::before在内容前插入、::after在内容后插入，都必须配合content属性。'
      },
      {
        q: '在Flex布局中，flex-direction的默认值为row，子元素默认从左到右排列。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: 'flex-direction默认row（横向），起点在左；改为column则纵向排列。'
      },
      {
        q: '按照现行CSS规范，伪元素选择器的书写使用一个冒号":"作为前缀。',
        opts: ['对（√）', '错（×）'],
        ans: 'B',
        ansText: '×',
        exp: '规范写法中伪元素用双冒号::（如::before），伪类用单冒号:（如:hover），这也是两者的直观区别之一。'
      },
      {
        q: '当多个样式规则优先级相同时，写在后面的样式会覆盖前面的样式。',
        opts: ['对（√）', '错（×）'],
        ans: 'A',
        ansText: '√',
        exp: '这就是CSS的层叠性：优先级相同时，后写的覆盖先写的（就近原则的体现）。'
      }
    ]
  }
]

// 判断题防错处理：正确选项一律由ansText（√/×）自动推导，
// 避免 ans 字段手写与答案不一致导致高亮错误
papers.forEach((p) =>
  p.judge.forEach((item) => {
    item.ans = item.ansText === '√' ? 'A' : 'B'
  })
)

// ============ 套题切换与统计 ============
const cur = ref('b1')
const randPaper = ref(null)

// 随机测：从6套卷的题库中不分难度随机抽题，组成本次随机卷
function buildRandPaper() {
  const pool = (key) => papers.flatMap((p) => p[key])
  const shuffle = (arr) => {
    const a = [...arr]
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1))
      ;[a[i], a[j]] = [a[j], a[i]]
    }
    return a
  }
  return {
    id: 'rand' + Date.now(),
    name: '随机测（基础+进阶混合）',
    single: shuffle(pool('single')).slice(0, 6),
    multi: shuffle(pool('multi')).slice(0, 2),
    judge: shuffle(pool('judge')).slice(0, 4)
  }
}

const curPaper = computed(() => (cur.value === 'rand' ? randPaper.value : papers.find((p) => p.id === cur.value)))
const sections = computed(() => [
  { title: '一、单项选择题（共 6 题，每题只有一个正确答案）', list: curPaper.value.single, type: 's', multi: false },
  { title: '二、多项选择题（共 2 题，多选、少选、错选均不得分）', list: curPaper.value.multi, type: 'm', multi: true },
  { title: '三、判断题（共 4 题，对的打√，错的打×）', list: curPaper.value.judge, type: 'j', multi: false }
])

function switchPaper(id) {
  if (id === 'rand') {
    randPaper.value = buildRandPaper()
  }
  cur.value = id
  scrollToTitle()
}

// 切换套题后定位到试卷标题（如「基础卷 1」），而不是文章最开头
const titleEl = ref(null)

function scrollToTitle() {
  nextTick(() => {
    if (titleEl.value) {
      const y = titleEl.value.getBoundingClientRect().top + window.scrollY - 70
      window.scrollTo({ top: y, behavior: 'smooth' })
    } else {
      window.scrollTo({ top: 0, behavior: 'smooth' })
    }
  })
}

function toTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

// 下一套：按 基础1→2→3→进阶1→2→3 顺序循环（随机测时点「下一套」回到基础卷1）
const PAPER_ORDER = papers.map((p) => p.id)

function nextPaper() {
  const idx = PAPER_ORDER.indexOf(cur.value)
  cur.value = PAPER_ORDER[(idx + 1) % PAPER_ORDER.length]
  scrollToTitle()
}

const answeredCount = computed(() =>
  sections.value.reduce(
    (n, sec) =>
      n +
      sec.list.filter((_, i) => (picked[curPaper.value.id + sec.type + i] || '') !== '').length,
    0
  )
)
const totalCount = 12

function resetPaper() {
  for (const sec of ['s', 'm', 'j']) {
    for (let i = 0; i < 12; i++) {
      delete picked[curPaper.value.id + sec + i]
      delete visible[curPaper.value.id + sec + i]
    }
  }
  if (cur.value === 'rand') {
    // 重置随机卷 = 重新抽一套新题
    randPaper.value = buildRandPaper()
  }
}
</script>

# Html+Css自测练习

按老师发的考试相关的题型要求编写的 Html+Css 自测题，每套题型与考试一致：**单项选择题 6 题 + 多项选择题 2 题 + 判断题 4 题**（对应考试卷面第 1~6 题、第 15~16 题、第 20~23 题）。

点击上方按钮切换套题；「🎲 随机测」会从六套题的题库中不分基础与进阶，随机抽取单选 6 题 + 多选 2 题 + 判断 4 题组成一套新卷，每次点击都会重新抽题。点击选项作答：单选、判断题选完立即自动显示答案与解析；多选题可选多个选项，选好后点「核对答案」再判定，判定后本题锁定不可再改。正确项为绿色、错选项为红色。伪类、伪元素选择器属于进阶难度，安排在进阶卷中。

<style scoped>
.paper-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 18px 0 6px;
  padding: 14px;
  border-radius: 12px;
  background: linear-gradient(135deg, #eff6ff, #fdf4ff);
  border: 1px solid #e5e7eb;
}
.tabs-label {
  font-size: 13px;
  color: #6b7280;
  align-self: center;
  margin-right: 2px;
  font-weight: 600;
}
.tab-btn {
  border: 1px solid #d1d5db;
  border-radius: 8px;
  padding: 6px 18px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  background: #fff;
  color: #374151;
  transition: all 0.2s;
}
.tab-btn:hover {
  border-color: #3b82f6;
  color: #2563eb;
  transform: translateY(-1px);
}
.tab-btn.on {
  border-color: #3b82f6;
  background: #3b82f6;
  color: #fff;
  box-shadow: 0 2px 8px rgba(59, 130, 246, 0.35);
}
.tab-btn.rand {
  border-style: dashed;
  border-color: #a855f7;
  color: #a855f7;
}
.tab-btn.rand:hover {
  border-color: #a855f7;
  color: #7c3aed;
  background: #faf5ff;
  transform: translateY(-1px);
}
.tab-btn.rand.on {
  border-style: solid;
  border-color: #a855f7;
  background: linear-gradient(135deg, #a855f7, #6366f1);
  color: #fff;
  box-shadow: 0 2px 8px rgba(168, 85, 247, 0.35);
}
.paper-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  margin: 14px 0;
}
.paper-title {
  font-size: 18px;
  font-weight: 700;
  margin: 0;
  color: #1f2937;
}
.paper-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 13px;
  color: #6b7280;
}
.progress {
  background: #e5e7eb;
  border-radius: 4px;
  height: 8px;
  width: 120px;
  overflow: hidden;
}
.progress i {
  display: block;
  height: 100%;
  background: linear-gradient(90deg, #3b82f6, #8b5cf6);
  border-radius: 4px;
  transition: width 0.3s;
}
.reset-btn {
  border: 1px solid #d1d5db;
  background: #fff;
  color: #6b7280;
  border-radius: 8px;
  padding: 4px 14px;
  cursor: pointer;
  font-size: 13px;
}
.reset-btn:hover {
  border-color: #ef4444;
  color: #ef4444;
}
.quiz {
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 16px 18px;
  margin: 12px 0;
  background: #fff;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
  transition: box-shadow 0.2s;
}
.quiz:hover {
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.08);
}
.q {
  font-weight: 600;
  margin: 0 0 10px;
  line-height: 1.7;
  color: #1f2937;
}
.opts {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 12px;
}
.opt {
  display: block;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  padding: 7px 14px;
  cursor: pointer;
  background: #f9fafb;
  font-size: 14px;
  color: #374151;
  transition: all 0.15s;
}
.opt:hover {
  border-color: #3b82f6;
  color: #2563eb;
  background: #eff6ff;
}
.opt.pick {
  border-color: #3b82f6;
  background: #eff6ff;
  color: #2563eb;
  font-weight: 600;
}
.opt.ok {
  border-color: #16a34a;
  background: #f0fdf4;
  color: #16a34a;
  font-weight: 600;
}
.opt.bad {
  border-color: #dc2626;
  background: #fef2f2;
  color: #dc2626;
}
.ans-btn {
  border: 1px solid #3b82f6;
  background: #3b82f6;
  color: #fff;
  border-radius: 8px;
  padding: 4px 16px;
  cursor: pointer;
  font-size: 13px;
  transition: background 0.2s;
}
.ans-btn:hover {
  background: #2563eb;
}
.ans {
  margin-top: 12px;
  padding: 10px 14px;
  border-left: 3px solid #16a34a;
  background: #f0fdf4;
  border-radius: 6px;
  font-size: 14px;
  line-height: 1.7;
}
.ans p {
  margin: 4px 0;
}
.bottom-bar {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin: 24px 0 8px;
}
.next-btn,
.top-btn {
  border: none;
  border-radius: 8px;
  padding: 10px 30px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 600;
  transition: all 0.2s;
}
.next-btn {
  background: linear-gradient(135deg, #3b82f6, #6366f1);
  color: #fff;
  box-shadow: 0 2px 10px rgba(59, 130, 246, 0.35);
}
.next-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 14px rgba(59, 130, 246, 0.45);
}
.top-btn {
  border: 1px solid #d1d5db;
  background: #fff;
  color: #6b7280;
}
.top-btn:hover {
  border-color: #3b82f6;
  color: #2563eb;
  transform: translateY(-2px);
}
</style>

<div class="paper-tabs">
  <span class="tabs-label">选择套题：</span>
  <button
    v-for="p in papers"
    :key="p.id"
    class="tab-btn"
    :class="{ on: cur === p.id }"
    @click="switchPaper(p.id)"
  >{{ p.name }}</button>
  <button
    class="tab-btn rand"
    :class="{ on: cur === 'rand' }"
    @click="switchPaper('rand')"
  >🎲 随机测</button>
</div>

<div class="paper-head">
  <h2 class="paper-title" ref="titleEl">{{ curPaper.name }}</h2>
  <div class="paper-meta">
    <span>答题进度 {{ answeredCount }} / {{ totalCount }}</span>
    <span class="progress"><i :style="{ width: (answeredCount / totalCount) * 100 + '%' }"></i></span>
    <button class="reset-btn" @click="resetPaper">重置本卷</button>
  </div>
</div>

<div v-for="(sec, si) in sections" :key="si">
  <h3>{{ sec.title }}</h3>
  <div v-for="(item, i) in sec.list" :key="i" class="quiz">
    <p class="q">{{ i + 1 }}. {{ item.q }}</p>
    <div class="opts">
      <span
        v-for="(opt, j) in item.opts"
        :key="j"
        class="opt"
        :class="{
          pick: sec.multi
            ? (picked[curPaper.id + sec.type + i] || '').includes(L[j])
            : (picked[curPaper.id + sec.type + i] || '') === L[j],
          ok: visible[curPaper.id + sec.type + i] && item.ans.includes(L[j]),
          bad: visible[curPaper.id + sec.type + i]
            && (picked[curPaper.id + sec.type + i] || '').includes(L[j])
            && !item.ans.includes(L[j])
        }"
        @click="pick(curPaper.id + sec.type + i, L[j], sec.multi)"
      >{{ L[j] }}. {{ opt }}</span>
    </div>
    <button
      v-if="sec.multi && !visible[curPaper.id + sec.type + i] && (picked[curPaper.id + sec.type + i] || '')"
      class="ans-btn"
      @click="submitMulti(curPaper.id + sec.type + i)"
    >核对答案</button>
    <div v-show="visible[curPaper.id + sec.type + i]" class="ans">
      <p><b>答案：{{ item.ansText || item.ans }}</b></p>
      <p>解析：{{ item.exp }}</p>
    </div>
  </div>
</div>

<div class="bottom-bar">
  <button class="next-btn" @click="nextPaper">下一套 →</button>
  <button class="top-btn" @click="toTop">回到顶部 ↑</button>
</div>
