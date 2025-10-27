Here is a **complete solution with code and explanations** for automatically processing new files placed in an S3 bucket by using S3 event notifications, Amazon SQS, and a Java application (compatible for integrating with Guidewire if required):

***

### 1. **AWS Setup Steps**
#### S3 Bucket
- Create or select your S3 bucket (`my-input-bucket`).
- Optionally, use a folder/prefix (e.g., `input/`).

#### SQS Queue
- Create an SQS queue (`my-s3-event-queue`).
- In S3, configure an **event notification** for the relevant bucket/prefix so that “ObjectCreated” events are sent to this queue.  
  - This will send a message to the queue every time a file is uploaded.

#### Permissions
- SQS policy must allow the S3 bucket to send messages.
- The Java application must have permissions to read SQS and download from S3.

***

### 2. **Java Application Code**
You can run this as a standalone application, as part of a microservice, or within a Guidewire Integration Gateway if needed.

#### a) **Dependencies (Maven)**
```xml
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
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.17.1</version>
</dependency>
```
These libraries handle SQS, S3, and JSON parsing.

***

#### b) **Main Processing Class**

```java
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.sqs.SqsClient;
import software.amazon.awssdk.services.sqs.model.*;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.*;
import com.fasterxml.jackson.databind.*;

import java.io.InputStream;
import java.util.List;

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
        ObjectMapper mapper = new ObjectMapper();

        while (true) {
            ReceiveMessageRequest request = ReceiveMessageRequest.builder()
                    .queueUrl(queueUrl)
                    .maxNumberOfMessages(5)
                    .waitTimeSeconds(20)
                    .build();

            List<Message> messages = sqsClient.receiveMessage(request).messages();

            for (Message message : messages) {
                String s3EventJson = message.body();
                JsonNode root = mapper.readTree(s3EventJson);
                JsonNode records = root.path("Records");

                if (records.isArray() && records.size() > 0) {
                    String bucket = records.get(0).path("s3").path("bucket").path("name").asText();
                    String key = records.get(0).path("s3").path("object").path("key").asText();

                    // Download the file from S3
                    GetObjectRequest getObjectRequest = GetObjectRequest.builder()
                            .bucket(bucket)
                            .key(key)
                            .build();

                    try (InputStream s3Stream = s3Client.getObject(getObjectRequest)) {
                        // Process the file here (parse, route, store, etc.)
                        System.out.println("Processing file: " + key + " from bucket: " + bucket);
                        // Example: Print first few bytes, or call Guidewire's FileObject utility
                    }

                    // Delete the message from SQS after processing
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
**Explanation:**
- This class builds SQS and S3 clients.
- It runs an infinite loop that polls SQS for new S3 event messages.
- For each message, it parses the bucket and file key, downloads the S3 file, and processes it.
- After processing, the SQS message is deleted to avoid duplicate work.

***

#### c) **Running the Processor**

```java
public class Main {
    public static void main(String[] args) throws Exception {
        String sqsQueueUrl = "<SQS_QUEUE_URL>"; // e.g., https://sqs.ap-south-1.amazonaws.com/111111111111/my-s3-event-queue
        SqsClient sqsClient = SqsClient.builder().region(Region.AP_SOUTH_1).build();
        S3Client s3Client = S3Client.builder().region(Region.AP_SOUTH_1).build();

        SqsS3EventProcessor processor = new SqsS3EventProcessor(sqsClient, s3Client, sqsQueueUrl);
        processor.pollAndReadS3();
    }
}
```
**Explanation:**  
- This is the entry point of your app.
- It constructs the SQS/S3 clients, and starts the processor.

***

### 3. **How it Works (step-by-step summary)**
1. **Upload any file** to your S3 bucket (and configured folder/prefix).
2. S3 **sends an event notification** (as JSON) to your SQS queue.
3. Your Java process **polls SQS**, receives the notification, parses for bucket and key.
4. It **downloads the file from S3** using the AWS SDK.
5. You can add business logic to further process the file (parsing, validate, import to Guidewire, etc.).
6. **Processed SQS event is deleted** so the next event can be read.

***

#### **Guidewire-Specific Enhancements**
- If integrating directly with Guidewire:  
  - Wrap the downloaded S3 stream in a Guidewire FileObject and attach it to a claim/entity.
  - Use GW’s S3 abstraction (gws3), if configured, for storage/upload as desired.

***

This example lets you **reliably, automatically process every new file in your S3 folder**, triggered in real-time, and ready for Guidewire or other downstream logic. Adjust paths, regions, or business logic as needed for your use case and cloud setup.

Sources
