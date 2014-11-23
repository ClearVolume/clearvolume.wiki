# Java integration

ClearVolume is primarily a Java prjoect. Therefore, integration of ClearVolume into Java based microscope control software is the most straightforward. There two main API levels: the low-level interface provides just the core volume rendering capabilities, whereas the high-level API offers a more powerfull framework that supports filtering, time-shifting, asynchronous passing, remote viewing and more.

Please mote that the ClearVolume Java source code has tests and demos that are the best and most up-to-date information on how to use the library.

## Low-level interface

The low-level API has the simplicity of its elegance. The following code is sufficient to create a renderer and deisplay some synthetic volumetric data: 


```
#!java

final ClearVolumeRendererInterface lClearVolumeRenderer = ClearVolumeRendererFactory.newBestRenderer("ClearVolumeTest",768,768,2);

lClearVolumeRenderer.setTransfertFunction(TransferFunctions.getGrayLevel());
lClearVolumeRenderer.setVisible(true);

final int lResolutionX = 256;
final int lResolutionY = 256;
final int lResolutionZ = 256;

final int lLengthInBytes = lResolutionX * lResolutionY* lResolutionZ* 2;

final byte[] lVolumeDataArray = new byte[lLengthInBytes];

for (int z = 0; z < lResolutionZ; z++)
	for (int y = 0; y < lResolutionY; y++)
		for (int x = 0; x < lResolutionX; x++)
		{
			final int lIndex = 2 * (x + lResolutionX * y + lResolutionX * lResolutionY * z);
			lVolumeDataArray[lIndex + 1] = (byte) (((byte) x ^ (byte) y ^ (byte) z));
		}

		lClearVolumeRenderer.setVolumeDataBuffer(ByteBuffer.wrap(lVolumeDataArray), lResolutionX, lResolutionY, lResolutionZ);
		lClearVolumeRenderer.requestDisplay();

		while (lClearVolumeRenderer.isShowing())
		{
			Thread.sleep(100);
		}

		lClearVolumeRenderer.close();

}
```
