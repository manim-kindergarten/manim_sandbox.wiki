位于文件`manimlib/mobject/svg/text_mobject.py`

含有两个类
- [`Text`](#Text类)
- [`TextSetting`](#TextSetting类)

## `Text`类
父类为`SVGMobject`
- Demo
  ----
  ```
  from manimlib.imports import *
  
  class Demo(Scene):
      def construct(self):
          text = Text('Hello, world!')
          self.play(Write(text))
          
  ```
  ![introduction](https://user-images.githubusercontent.com/47266984/62842441-e742f080-bce4-11e9-867f-df340d4351a0.png)

- 参数
  ----
  - **`text`**:
    - 接收一个`str`，如`'Hello, world!'`
    - 不支持LaTex语法
    - 如果只有一行，字符串前后的空格会被忽略
    - `\t`不支持
  - **`color`**:
    - 接收一个`str`，如`'#FFFFFF'`
    - 或者是定义在`constants.py`里的颜色常量，如`BLUE`
    - Demo
      - `text = Text('Hello', color=BLUE)`
      ![color](https://user-images.githubusercontent.com/47266984/62842460-0a6da000-bce5-11e9-9f88-6d8d74ad8041.png)
  - **`t2c`**:
    - `text2color`的缩写
    - 接收一个`dict`，如`{'text': color}`
    - 或者切片模式，如`{'[1:4]': color}`
    - Demo
      - `text = Text('Hello, world!', t2c={'world':BLUE})`
      ![t2c](https://user-images.githubusercontent.com/47266984/62842523-5d475780-bce5-11e9-9b8d-31168ba27f65.png)
  - **`gradient`**:
    - 接收一个`tuple`，如`(BLUE, GREEN, '#FFFFFF')`
    - Demo
      - `text = Text('Hello', gradient=(BLUE, GREEN))`
      ![gradient](https://user-images.githubusercontent.com/47266984/62842527-659f9280-bce5-11e9-8aaa-79560690d633.png)
  - **`t2g`**:
    - `text2gradient`的缩写
    - 接收一个`dict`，如`{'text': (BLUE, GREEN, '#FFFFFF')}`
    - 或者切片模式，如`{'[1:4]': (BLUE, GREEN, '#FFFFFF')}`
    - Demo
      - `text = Text('Hello, world!', t2g={'world':(BLUE, GREEN)})`
      ![t2g](https://user-images.githubusercontent.com/47266984/62842552-8c5dc900-bce5-11e9-87e5-8ea5c4d3448f.png)
  - **`font`**:
    - 接收一个`str`, 如`'Source Han Sans'`，请确保字体名正确
    - 不支持直接读取给定的字体文件路径，必须先将字体安装到系统中才能使用
    - Demo
      - `text = Text('Hello', font='Source Han Sans')`
      ![font](https://user-images.githubusercontent.com/47266984/62842559-98e22180-bce5-11e9-9b5c-a41b04efcc7f.png)
  - **`t2f`**:
    - `text2font`的缩写
    - 接收一个`dict`，如`{'text': 'Source Han Sans'}`
    - 或者切片模式，如`{'[1:4]': 'Source Han Sans'}`
    - Demo
      - `text = Text('Hello, world!', t2f={'world':'Forte'})`
      ![t2f](https://user-images.githubusercontent.com/47266984/62842574-a8fa0100-bce5-11e9-9980-32332e3f6e92.png)
  - **`slant`**:
    - 斜体选项: `NORMAL`或者`ITALIC`
    - 其实还有一个`OBLIQUE`，但是貌似效果跟`ITALIC`一样
    - Demo
      - `text = Text('Hello', slant=ITALIC)`
      ![slant](https://user-images.githubusercontent.com/47266984/62842580-b0b9a580-bce5-11e9-8bd3-06ad0c7a9bbc.png)
  - **`t2s`**:
    - `text2slant`的缩写
    - 接收一个`dict`，如`{'text': ITALIC}`
    - 或者切片模式，如`{'[1:4]': ITALIC}`
    - Demo
      - `text = Text('Hello, world!', t2s={'world':ITALIC})`
      ![t2s](https://user-images.githubusercontent.com/47266984/62842584-b616f000-bce5-11e9-84cf-9aaeb2188a87.png)
  - **`weight`**:
    - 字重(粗细)选项: `NORMAL`或者`BOLD`
    - 目前只支持调用`NORMAL`和`BOLD`是因为底层的包不支持其它选项
    - 如果想用Light、Condensed等选项可以在调用字体的时候声明，如`'Open Sans Light'`
    - 更多有关Light等选项的问题，可以参考: https://github.com/3b1b/manim/issues/884
    - Demo
      - `text = Text('Hello', weight=BOLD)`
      ![weight](https://user-images.githubusercontent.com/47266984/62842593-be6f2b00-bce5-11e9-9c01-4bd7637b65a4.png)
  - **`t2w`**:
    - `text2weight`的缩写
    - 接收一个`dict`，如`{'text': BOLD}`
    - 或者切片模式，如`{'[1:4]': BOLD}`
    - Demo
      - `text = Text('Hello, world!', t2w={'world':BOLD})`
      ![t2w](https://user-images.githubusercontent.com/47266984/62842598-c4fda280-bce5-11e9-8259-402b71b78dab.png)
  - **`size`**:
    - 不建议使用
    - 接收一个数且该数要大于0.1
    - 不是线性的，因为`SVGMobject`的缩放逻辑有点迷
    - 如果小于0.1可能会出现锯齿
    - 目前与MUnit没有关联，所以玄学调参
    - 如果需要精确控制大小，建议使用`.scale()`
    - Demo
      - `text = Text('Hello', size=5)`
      ![size](https://user-images.githubusercontent.com/47266984/62842605-c929c000-bce5-11e9-8ae6-7542d129165b.png)
  - **`lsh`**:
    - `line_spacing_height`的缩写
    - 不建议使用
    - 默认与`size`相等
    - 非线性(存疑)
    - 与MUnit没有关联
    - Demo
      - `text = Text('Hello\nWorld', lsh=1.5)`
      ![lsh](https://user-images.githubusercontent.com/47266984/62842611-cf1fa100-bce5-11e9-9831-dcf23a5021b3.png)
  - 其它:
    - 还有一些从`Mobject`继承来的参数也可以使用
    - 如: `fill_color`、`fill_opacity`、`stroke_color`、`stroke_width`
    - 并不建议使用`stroke_color`和`stroke_width`
    - 因为大多数字体生成的`svg path`不是封闭的，使用`stroke`可能会出现显示错误
    - 如果出现显示错误，请检查`stroke_width`是否为0，如果不为0，请设置为0
    - 更多有关显示错误的原因，请参考: https://github.com/3b1b/manim/pull/889 


- CONFIG中属性
  ----
  - Mobjcet:
    - **`color`**: 默认为`WHITE`
    - **`heigth`**: 默认为`None`
  - Text:
    - **`font`**: 默认为`''`
    - **`gradient`**: 默认为`None`
    - **`lsh`**: 默认为`-1`
    - **`size`**: 默认为`1`
    - **`slant`**: 默认为`NORMAL`
    - **`weight`**: 默认为`NORMAL`
    - **`t2c`**: 默认为`{}`
    - **`t2f`**: 默认为`{}`
    - **`t2g`**: 默认为`{}`
    - **`t2s`**: 默认为`{}`
    - **`t2w`**: 默认为`{}`


- 方法
  ----
  - Mobject:
    - **`set_color(self, color)`**:
      - `text.set_color(BLUE)`
      - `text[7:12].set_color(BLUE)`
    - **`set_color_by_gradient(self, gradient)`**:
      - `text.set_color_by_gradient(BLUE, GREEN)`
      - `text[7:12].set_color_by_gradient(BLUE, GREEN)`
  - Text:
    - **`set_color_by_t2c(self, t2c)`**:
      - `text.set_color_by_t2c({'world':BLUE})`
    - **`set_color_by_t2g(self, t2g)`**:
      - `text.set_color_by_t2g({'world':(BLUE, GREEN)})`

- 其它
  ----
    - 切片模式:
    ```
    text = Text(
        'Google', 
        t2c={
            '[:1]':'#3174f0', '[1:2]':'#e53125', 
            '[2:3]':'#fbb003', '[3:4]':'#3174f0', 
            '[4:5]':'#269a43', '[5:]':'#e53125',
        }
    )
    
    ```
    ![accurate_mode](https://user-images.githubusercontent.com/47266984/62842622-e3639e00-bce5-11e9-9eae-e9c775bf94b3.png)

    - UTF-8:
    ```
    from manimlib.imports import *

    script = '''
    Hello
    你好
    こんにちは
    안녕하세요
    '''

    class Demo(Scene):
        def construct(self):
            text = Text(script, font='Source Han Sans')
            self.play(Write(text))

    ```
    ![utf-8](https://user-images.githubusercontent.com/47266984/62842747-ddba8800-bce6-11e9-84bd-c633ad1d7c4d.png)
    - 目前对GBK(中日韩)文字的支持没有太大问题
    - 但是对于其它文字，如印度语、阿拉伯语的显示有很大问题


## `TextSetting`类
临时类，只是用来传递一下参数，方便底层实现，下个版本应该会消失