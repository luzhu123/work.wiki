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
add Watermark:
