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
1、com.bkjk.contract.service.impl.SealAndPdfImpl

方法：add Watermark,generateImg,getPdfTemplateByFormId,sealContract,generatePdf,getStorageUrlById
getPdfTemplateByFormId：
根据表单id,合同号查询

addWatermark:给文件加水印，文件读取文件，拿到二进制数据写在一个新的文件里面，读取水印，写在另一个文件里面PDFGenerateServiceImpl#addWaterMark
