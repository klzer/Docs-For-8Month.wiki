分辨率`<br/>`
dpi:dot per inch, 一英寸上的像素数；windows默认dpi=96，Apple默认dpi=72;
ppi:point per inch,类dpi概念；
长度
pt:point,绝对长度单位，1pt=1/72inch(2.54cm)
px:pixel,相对长度单位，会随着终端dpi的变化而转换为不同绝对长度的单位，1px=72/dpi（pt），例如windows默认字体16px=16*72/96=12pt;
安卓dp
在Android中，规定以160dpi为基准（320*480），1dip=1px，如果密度是320dpi，则1dip=2px，以此类推，关系式：dp与px换算公式：px值 = dp值 * (dpi / 160)
 1. 理解1：相同dp在不同dpi上的尺寸是不一样的，px的值随着dpi的增加而成比例增加；
 2. 理解2： ldpi:mdpi:hdpi:xhdpi:xxhdpi:xxxdpi = 0.75:1:1.5:2:3:4 = 3:4:6:8:12:16，即12dp的手机icon尺寸，在ldpi上为36px*36px，mdpi上为：48px*48px,...