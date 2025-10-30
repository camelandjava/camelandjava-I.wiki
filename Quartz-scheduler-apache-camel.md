package acc.iglivanspolicy;

import acc.iglivanspolicy.localstack.LocalStackSupport;
import gw.api.ig.GwUtilities;
import gw.api.ig.failure.FailureConfiguration;
import gw.api.ig.logging.GwLogger;
import gw.impl.ig.failure.DefaultFailureConfiguration;
import gw.impl.ig.route.GwRouteBuilder;
import jakarta.inject.Named;
import software.amazon.awssdk.services.s3.S3Client;

/**
 * This route is responsible for scheduling the download of failed IVANS policy
 * downloads from S3,
 * and send to Translation API
 */
@Named
public class IvansDownloadS3ScheduleRoute extends GwRouteBuilder {
    @Override
    public FailureConfiguration<?> createFailureConfiguration() {
        return new DefaultFailureConfiguration();
    }

    @Override
    public void configure() throws Exception {
        if ("true".equals(System.getenv("LOCALSTACK_ENABLED"))) {
            connectLocalstack();
        }
        
        GwUtilities utilities = GwUtilities.get(getContext());
        GwLogger gwLogger = utilities.getLogUtils();
        
        if ("true".equals(utilities.getIgvalnsdownload_GwS3PolicyFailDownloadRoute_scheduler_enabled())) {
            gwLogger.info("Scheduler disabled for GwS3PolicyFailDownloadRoute", Constants.INFO);
            return;
        }

        gwLogger.info("IvansDownloadS3ScheduleRoute is calling.", "INFO_EVENT");
        from("master:iglIvansS3ScheduleRoute")
            .quartz("ivanspolicydownload.loadTimer?cron={{ivansfalldownload.cron.expression}}&stateful=true")
            .routeId(this.getClass().getSimpleName())
            .log("IvansDownloadS3ScheduleRoute: Running the scheduled route")
            .to("direct://gwS3PolicyFailDownloadRoute");
    }

    private void connectLocalstack() {
        S3Client localS3Client = LocalStackSupport.createLocalS3Client();
        LocalStackSupport.createLocalBucket(localS3Client, "local-bucket");
        bindToRegistry("S3Client", localS3Client);
    }
}
