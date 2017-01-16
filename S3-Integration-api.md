Call below line to upload docs to s3:

`**$this->s3upload($tmp_file, $filename);**`

If uploaded successfully return link of that doc else return false;


S3 Credentials:

if (!defined('awsAccessKey')) define('awsAccessKey', 'XXXXXXXXXXXXXXX');

if (!defined('awsSecretKey')) define('awsSecretKey', 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX');

if (!defined('Bucket')) define('Bucket', 'XXXXXXXX');

if (!defined('BucketUrl')) define('BucketUrl', 'https://s3-us-west-2.amazonaws.com/');