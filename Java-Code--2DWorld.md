Welcome to the Exploration-of-event-segmentation-theory-using-LSTM wiki!

#Java Code#

## projects ##
###  2DWorld ###
The 2D world is a testbox for bouncing ball in 2 or 3 dimensional world.
The purpose it to train my Long-Short term memory NN (LSTM) to learn this environment in 2d or 3d, so it can be used in future more complicated simulator, i.e.,
DiskWorldEar.

The file Main2_2D.java is the where the main method is located. 
Running that Java file to start.

/FILES:


HLSTM.java -the main learing model

Ball2D.java -stores the object class of the bouncing ball.

SampleSequencer.java 

	assembles the input data and target to a matrix, in order
	to make data understandable to HLSTM.java.

PAO.java
	a repository of miscellaneous matrix opertation methods.

/Obsolete Files:

LUDecom.java - Inverse Matrix operation.

Main.java -The earlest version of bouncing ball main mehtod

test.java -Where you can do arbitrary test.  
