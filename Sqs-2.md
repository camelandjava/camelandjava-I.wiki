Here is a **complete example** integrating Guidewire, SQS, and S3 using a typical enterprise approach with SQS event triggers and Guidewire-compatible Java code. This solution reads SQS messages triggered by S3 events and retrieves the corresponding S3 file for processing.

***

### Dependencies (Maven)
Add these dependencies to your `pom.xml`:

```xml
<!-- AWS SDK v2 for SQS and S3 -->
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>sqs</artifactId>
    <version>2.20.160</version>
</dependency>
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>s3</artifactId>
    <version>2.20.160</version>
</dependency>
<!-- Jackson for JSON parsing -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.17.1</version>
</dependency>
```

***

### Configuration Steps

#### 1. **Enable S3 Event Notifications**
- In AWS, configure your S3 bucket to send “ObjectCreated” events to an SQS queue (see previous guidance).[1][2][3]

***

#### 2. **Create SQS & S3 Clients**

```java
import software.amazon.awssdk.services.sqs.SqsClient;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.regions.Region;

SqsClient sqsClient = SqsClient.builder().region(Region.AP_SOUTH_1).build();
S3Client s3Client = S3Client.builder().region(Region.AP_SOUTH_1).build();
```

***

#### 3. **SQS Polling Loop and S3 File Retrieval**

```java
import software.amazon.awssdk.services.sqs.model.*;
import software.amazon.awssdk.services.s3.model.*;
import java.io.InputStream;
import java.util.List;
import com.fasterxml.jackson.databind.*;

public class SqsS3EventProcessor {

    private final SqsClient sqsClient;
    private final S3Client s3Client;
    private final String queueUrl;

    public SqsS3EventProcessor(SqsClient sqsClient, S3Client s3Client, String queueUrl) {
        this.sqsClient = sqsClient;
        this.s3Client = s3Client;
        this.queueUrl = queueUrl;
    }

    public void pollAndReadS3() throws Exception {
        while (true) {
            ReceiveMessageRequest request = ReceiveMessageRequest.builder()
                    .queueUrl(queueUrl)
                    .maxNumberOfMessages(5)
                    .waitTimeSeconds(20)
                    .build();

            List<Message> messages = sqsClient.receiveMessage(request).messages();

            for (Message message : messages) {
                // 1. Parse SQS message (S3 event notification)
                String s3EventJson = message.body();
                ObjectMapper mapper = new ObjectMapper();
                JsonNode root = mapper.readTree(s3EventJson);
                JsonNode records = root.path("Records");
                if (records.isArray() && records.size() > 0) {
                    String bucket = records.get(0).path("s3").path("bucket").path("name").asText();
                    String key = records.get(0).path("s3").path("object").path("key").asText();

                    // 2. Retrieve file from S3
                    GetObjectRequest getObjectRequest = GetObjectRequest.builder()
                            .bucket(bucket)
                            .key(key)
                            .build();
                    try (InputStream s3Stream = s3Client.getObject(getObjectRequest)) {
                        // Process or store the file as needed (e.g., pass to Guidewire FileObject, etc.)
                        System.out.println("Read file: " + key + " from bucket: " + bucket);
                        // Add your file handling logic here
                    }

                    // 3. Delete the message from SQS after processing
                    sqsClient.deleteMessage(DeleteMessageRequest.builder()
                            .queueUrl(queueUrl)
                            .receiptHandle(message.receiptHandle())
                            .build());
                }
            }
        }
    }
}
```

***

#### 4. **How to Run**

```java
public class Main {
    public static void main(String[] args) throws Exception {
        String sqsQueueUrl = "<YOUR_SQS_QUEUE_URL>"; // e.g., https://sqs.ap-south-1.amazonaws.com/123456789012/your-s3-events-queue
        SqsClient sqsClient = SqsClient.builder().region(Region.AP_SOUTH_1).build();
        S3Client s3Client = S3Client.builder().region(Region.AP_SOUTH_1).build();

        SqsS3EventProcessor processor = new SqsS3EventProcessor(sqsClient, s3Client, sqsQueueUrl);
        processor.pollAndReadS3();
    }
}
```

***

### Important Points
- This code runs an **infinite loop**, continually polling SQS for S3 event messages and processing new files as they arrive.
- Adjust file processing logic for your Guidewire integration (e.g., create a `FileObject`, handle metadata, update claim/policy records, etc.).
- IAM permissions must allow the app to receive/delete SQS messages and get objects from S3.

***

This code gives you a **full working pattern** for connecting SQS events to file processing from S3 folders, ready for integration with Guidewire downstream logic or file-object workflows.

Sources
[1] Configuring a bucket for notifications (SNS topic or SQS ... https://docs.aws.amazon.com/AmazonS3/latest/userguide/ways-to-add-notification-config-to-bucket.html
[2] Amazon S3 Event Notifications https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
[3] How To: S3 Event Notifications To SQS (2 Min) | AWS https://www.youtube.com/watch?v=7vDqYSM6WBw
