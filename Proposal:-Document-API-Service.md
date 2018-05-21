Summary
Files can be uploaded to the API and related to an appraisal. They can be uploaded prior to saving the appraisal, however only valid files can be associated with an appraisal. When an appraisal is created, the location of the file can be included as part of the appraisal.

Design
Appraisals can reference one or more documents within the form data.
These documents will not be shared across other appraisals.
Documents can only exist within the context of an appraisal.
Any document that is not tied to an appraisal will be eventually deleted.
Storage
Documents will be stored in S3 in separated folders by company. Thus, each company will have a folder within the S3 bucket. Within that folder, a folder will be created and named with the SHA1 of the appraisal UUID.

Example:

s3.amazonaws.com/docs.firstaccess-dev.io/demo-company/3a386db1f5bec1ba145bc1ba702d5432/my_document.pdf
API Reference
POST /documents/upload
Request
Headers
Header	Description	Required
Authorization	Token or access key. The caller must be authorized for uploading documents.	Yes
Content-Type	Optional header to indicate a request body containing options.	No
Request Body
The request body if sent should be JSON and include a body with a mimetype. To get a list of accepted mime-types, send an OPTIONS request to the /documents endpoint. The response will include an Access-Control-Allow-Content-Types header.

The maximum file size allowed is 5MB.

Param	Type	Description	Required
filename	string	The name of the file to upload.	Yes
mimetype	string	The mimetype of the file being uploaded.	No
size	int	Optional file size in bytes for the uploaded file.	No
Example request:

{
  "document": {
    "mimetype": "application/pdf",
    "filename": "document_file.pdf",
    "size": 400499
  }
}
Response
The response will be JSON containing a single signed URL for sending a multi-part upload. A presigned URL will be available for the app to upload a file within a 15 minute time frame. If the user is unable to do so within this time frame, the application must request a new pre-signed URL from the API using the same request.

An example presigned URL has the form:

https://s3.amazonaws.com/#{S3_BUCKET}/#{path}?AWSAccessKeyId=#{S3_ACCESS_KEY_ID}&Expires=#{expire_date}&Signature=#{signature}
It's reasonable for the application to check the Expires to ensure the URL is still valid.

Example for a successful POST.

{
  "id": "f61ae2e1-44e5-44a8-8f49-94c66da5233c",
  "uri": "https://s3.amazonaws.com/documents.firstaccess-dev.io/demo-company/3a386db1f5bec1ba145bc1ba702d5432/?AWSAccessKeyId=ACDBDBCDBDBDDC&Expires=112333827&Signature=uasiue84328384"
}
The response will contain a new id for the document. When updating the appraisal, you can pass in this value to associate the appraisal with the document.

To upload the file, send a PUT request to the uri with the file contents. Refer to AWS S3 REST API for more information:

https://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAPI.html
Errors
The following errors will be return in the case of an invalid request.

401 - If the user is unauthorized
400 - If the mimetype is invalid, or any required parameters are invalid or missing.
All other errors will result in 500.

DELETE /documents/:document_id
This endpoint will be used to remove a document.