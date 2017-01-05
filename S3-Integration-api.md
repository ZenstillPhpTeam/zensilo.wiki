Call below line to upload docs to s3:

`**$this->s3upload($tmp_file, $filename);**`

If uploaded successfully return link of that doc else return false;


S3 Credentials:

if (!defined('awsAccessKey')) define('awsAccessKey', 'AKIAIWLRT2Q36RRFB7MQ');

if (!defined('awsSecretKey')) define('awsSecretKey', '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');

if (!defined('Bucket')) define('Bucket', 'zensilo');

if (!defined('BucketUrl')) define('BucketUrl', 'https://s3-us-west-2.amazonaws.com/');