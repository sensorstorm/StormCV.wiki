# Tips & Tricks

Remove the image from Frame objects as early in the topology as possible. Retaining images within Frames can consume a lot of bandwidth. A single Frame being processed by three bolts will also be be transmitted three times (unless bolts are located on the same server). Imagine how this affects the network load when processing each frame (encoded as JPG) from a large number of streams. Hence the tip is to ditch the actual images as early in the topology as possible and start processing the calculated features.

Whenever possible try to chain multiple operations within the same bolt, see example 4 how this can be done. This tip follows the reasoning from the one described above. Transmitting the same frame multiple times consumes more bandwidth and also CPU cycles due to (de)serialization.

# Extending StormCV

## Adding FileConnectors

StormCV requires registered FileConnector implementations to get files from remote locations. The current distribution only contains 2 connectors; one for local files and one for Amazon S3 buckets. It is possible to add connectors by implementing the FileConnector interface and register their classes within StormCVConfig. Fetchers that have to read remote files use registered connectors to do this. The schema of the URI pointing to some location is used to get the right connector. For example the URI ‘s3://bucket/some/path’ will be passed to the S3Connector because of its ‘s3’ schema. Fetchers do not need to be changed to make this work. The FileConnector functions that need to be implemented should speak for themselves: 

* init(StormCVConfig): is called directly after construction and enables connectors to initialize themselves, possibly using parameters registered in the config (for example username and password).

* moveTo(URI): moves the current working point (file or directory) to the specified URI

* ListFiles(): lists the files within the current working directory (if it is a directory)

* downloadAsFile(): download the current working file to the local filesystem and return the File reference once the download is done. Files should typically be downloaded to the local systems temp directory.

* uploadFile(File): uploaded the provided file to the current working point on the remote location

## Developing Fetchers

## Developing Operations

### SingleInputOperations

### BatchOperations

### OpenCV operations

StormCV contains the abstract class OpenCVOperation that makes it relatively easy to create Operations that work with OpenCV. Loading of the configured OpenCV library is done automatically when OpenCVOperation is extended. This also enables the use of utility functions to convert Java BufferedImages into OpenCV Mat objects and vice-versa. An example implementation that only does this conversion is shown below.

	// a dummy operation that will create and return Frame objects
	public class DummyOpenCVOperation extends OpenCVOperation<Frame> implements SingleInputOperation<Frame> {
		
		// nothing to prepare so this remains empty
		@Override
		protected void prepareOpenCVOp(Map stormConf, TopologyContext context) 
			throws Exception{}
		
		// execute is called by the bolt that received input
		@Override
		public List<Frame> execute(Frame input) throws Exception {
			// create Mat object
			Mat mat = bytes2Mat(input.getImageBytes());
			// turn mat back into an image (or bytes representing the image)
			BufferedImage image = Mat2ImageBytes(mat, Frame.JPG_IMAGE);
			// put the image back in the Frame object
			input.setImage(image, Frame.JPG_IMAGE);
			// return your result
			return frame;
		}
	}

## Developing Batchers

## Advanced elements

### Grouping operations within Bolts

### Developing CustomGroupings?

### Extending the model