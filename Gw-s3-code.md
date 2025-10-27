Here is the **core logic** extracted from your provided image. This is the Java code in your `StorageProcessor` class, responsible for processing file objects and building the path for storing files in S3, typically via the Guidewire ("gws3") integration:

```java
import com.guidewire.memic.integrationgateway.model.igfiles.FileObject;
import gw.api.ig.GwUtilities;
import org.apache.camel.Exchange;
import org.apache.camel.Processor;
import java.util.List;

public class StorageProcessor implements Processor {
    private int index = 0;

    @Override
    public void process(Exchange exchange) throws Exception {
        var index = exchange.getProperty(Exchange.SPLIT_INDEX, Integer.class);
        var fileList = exchange.getProperty("fileList", List.class);
        var currentItem = (FileObject) fileList.get(index);
        var content = currentItem.fileContent;
        exchange.getMessage().setBody(content);

        var logger = GwUtilities.getLogUtils(exchange.getContext());
        var grn = GwUtilities.getGrnUtils(exchange.getContext());
        logger.info("Logging context info!!", "Full Quote Route Builder");
        logger.info(grn.toString(), "GRN INFO");
        logger.info(grn.getDeploymentId().toString(), "GRN Deployment ID");
        var planet = grn.getDeploymentId().get().getPlanet();
        var planetClass = grn.getDeploymentId().get().getPlanetClass().planetClass;
        logger.info("PLANET AND CLASS ARE: " + planet + planetClass, "Planet and class");
        var s3Path = "/pc/inbound-files/pending/portal/" + planet + "/" + planetClass + "/" + currentItem.filePath + "/" + currentItem.fileName;
        var localPath = "file:" + currentItem.filePath + "/" + "fileName=" + currentItem.fileName;
        logger.info(s3Path, "s3 filePath");
        logger.info(localPath, "local filePath");

        if (planetClass == null || planetClass.equalsIgnoreCase("local")) {
            exchange.getIn().setHeader("storageUrl", localPath);
        } else {
            exchange.getIn().setHeader("storageUrl", s3Path);
        }
    }
}
```

### What This Code Does
- Retrieves the current file object from a list by split index.
- Constructs both a local file path and an S3 file path using context such as `planet`, `planetClass`, `filePath`, and `fileName`.
- Sets a header (`storageUrl`) to either the S3 or local path, depending on logic.
- Prepares the file content and metadata for handing off to a downstream processor or storage utility (e.g., Guidewire's gws3 component for S3 storage).

You can use this logic as a base when implementing file storage operations in S3 via Guidewire's gws3 utility. For actual upload, a separate downstream processor or Guidewire integration will pick up the `storageUrl` and write to S3.

Sources
