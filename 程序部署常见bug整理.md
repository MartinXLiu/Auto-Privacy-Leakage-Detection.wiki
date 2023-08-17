# 程序部署常见bug

## DataPreprocessing.py

### **错误1**:170行ket = wc.Dispatch("Ket.Application")

**报错信息**: pywintypes.com_error: (-2147221005, '无效的类字符串', None, None)

**解决方案**:这个问题是说系统中没有注册 Ket.Application 这个类的 COM 对象，需要安装wps



### **错误2**:Error while extracting text from image tesseract not installed not in vour PATH. See README file for information more.

**解决方案**:识别jpg和png用到Tesseract OCR，需要安装[Tesseract OCR引擎](https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-w64-setup-5.3.1.20230401.exe)(这里是Windows系统的exe文件)，安装后找到Tesseract的安装路径如：C:\Program Files\Tesseract-OCR ，进而添加“系统变量”，找到名为Path的变量，添加 C:\Program Files\Tesseract-OCR，重启pycharm即可调用ocr