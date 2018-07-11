业务整理：
目前对外暴露的服务：
```
   <dubbo:service interface="com.bkjk.contract.api.editor.SealAndPdfApi" ref="sealAndPdfApi" />
    <dubbo:service interface="com.bkjk.contract.api.editor.FormEditorApi" ref="formEditorApi" />
    <dubbo:service interface="com.bkjk.contract.api.editor.ProductManageApi" ref="productManageApi" />
    <dubbo:service interface="com.bkjk.contract.api.editor.FileProcessingApi" ref="FileProcessingApi" />
    <dubbo:service interface="com.bkjk.contract.api.editor.EditConfigApi" ref="EditConfigApi" />
    <dubbo:service interface="com.bkjk.contract.api.editor.SftpFileApi" ref="SftpFileApi" />
```
# 1、com.bkjk.contract.service.impl.SealAndPdfImpl
方法：`add Watermark,generateImg,getPdfTemplateByFormId,sealContract,generatePdf,getStorageUrlById`
  ## 1.1 getPdfTemplateByFormId：
根据表单ID查询custom_form表，获取CustomForm信息
根据表单ID查询form_fields_config表，获取FieldSource信息,遍历FieldSource列表，将fieldSource放入一个新的list,然后对文档的html进行编码处理，并将“_”转化为空格（<u>&nbsp; </u>）-----具体的处理逻辑这里不做纠结。
根据表单ID获取pdf相关属性，构建pdf文件头
最后生成一个pdf模板
 ##  1.2 addWatermark:给文件加水印，文件读取文件，拿到二进制数据写在一个新的文件里面，读取水印，写在另一个文件里面 PDFGenerateServiceImpl#addWaterMark
  ## 1.3 generatePdf：根据表单id，表单html,头文字，是否水印这些参数生成pdf，并上传到服务器
