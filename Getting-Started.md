Brief instructions on setting up the development environment, running apps locally, training the model, and deploying to the server

## Contents
1. <a href="#pre">Prerequisite Software</a>
1. <a href="#dev">Launching Dev Environments</a>
   1. <a href="#backend">Launch Backend and Website Locally</a>
   1. <a href="#android">Launch Android App Locally</a>
   1. <a href="#database">Access Database Locally</a>
1. <a href="#train">Training TensorFlow Model</a>
   1. <a href="#dataset">Dataset Gathering</a>
   1. <a href="#classification">Image Classification Model Instructions</a>
   1. <a href="#object">Object Detection Model Instructions</a>
1. <a href="#deploy">AWS Deployment</a>

<a name="pre" />

## Prerequisite Software
List of software and dependencies required to create a successful dev environment:

* [Visual Studio 2017 Community](https://visualstudio.microsoft.com/downloads/) (running backend locally)
  * [AWS Toolkit for Visual Studio 2017](https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.AWSToolkitforVisualStudio2017) (optional, required for deploying)
  * [.NET Core 2.1.7 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.1) (optional, required to run backend locally from CLI)
* [Node.js](https://nodejs.org/en/) (running website locally)
* [pgAdmin4](https://www.pgadmin.org/download/) (connecting to db locally)

Download and install the above listed software, all other dependencies will be built when ran via NuGet and NPM package managers

<a name="dev" />

## Launching Dev Environment

<a name="backend" />

### Launch Backend and Website Locally
The backend and website is ran locally inside of Visual Studio by the following steps:

1. Clone the repository
```bash
git clone repo
```
2. Contact @kippmr to get the appsettings.json file for the database login credentials
```bash
mv /appsettings.json /repo/solution/pinpointr/pinpointr
```
3. Open the solution file in Visual Studio located at "repo/solution/pinpointr/pinpointr.sln"
4. Once the solution is opened click Build -> Build Solution
5. After build completes, click Debug -> Start Debugging

The website will now launch to https://localhost:5001/

View and test the API by adding [/swagger](https://localhost:5001/swagger) to the end of localhost:5001

<a name="android" />

###  Launch Android App Locally
1. Download the app from github
2. Download and open [Android Studio](https://developer.android.com/studio/)
3. Follow the steps to [open the project](https://github.com/dogriffiths/HeadFirstAndroid/wiki/How-to-open-a-project-in-Android-Studio) 
4. Follow these [steps](https://developer.android.com/training/basics/firstapp/running-app) to set up your device (your phone or emulator)
4. Run -> Run 'app'

<a name="database" />

### Access Database Locally
Database is accessed by connecting to the host in pgAdmin4 following these steps:

1. Run pgAdmin4
2. Click "Add New Server"
3. Under "General" tab enter a name, ie. "pinpointr"
4. Under "Connection" tab fill out Host/Port/Username/Password according to appsettings.json file, alternatively ask @kippmr for login credentials
5. Check "Save Password"
6. Click "Save"

<a name="train" />

## Training TensorFlow Model

<a name="dataset" />

### Dataset Gathering 
#### Video to Image Conversion

Take a video (or several) of the object, moving around the object, getting as many different angles and different lighting combinations as possible. Make sure you are keeping the object in focus at all times of the video.


1. Go to Video Directory
```bash
ffmpeg -i training_photos.mp4 thumb%04d.jpg -hide_banner
```

2. Move photos to folder in tf_files with folder name as category name (NOTE: must be at least 2 category folders). Also remember to remove the video (.mp4) files

<a name="classification" />

### Image Classification Model Instructions
1. Put your Dataset Directory in the tf_files Directory

The dataset should contain a root and list of sub-directories, with the root named as the set of classes/objects, and each subdirectory named as a class/object and filled with images of that class/object. Note: there must be at least 2 class directories.
2. Navigate to Root of Project 
```bash
cd [Scene-Sense Project Folder] 
```

Depending on permissions, a virtual environment may be needed: 
 
```bash 
virtualenv venv

virtualenv venv --system-site-packages

source venv/bin/activate
```

3. Set Image Size Parameters
```bash
IMAGE_SIZE=224
ARCHITECTURE="mobilenet_0.50_${IMAGE_SIZE}"
```

4. Start Tensorboard
```bash
tensorboard --logdir tf_files/training_summaries &
```
(ignore warnings) 

Note: if already running:
```bash
pkill -f "tensorboard"
```

5. Run the Training
```bash
python -m scripts.retrain \
  --bottleneck_dir=tf_files/bottlenecks \
  --model_dir=tf_files/models/"${ARCHITECTURE}" \
  --summaries_dir=tf_files/training_summaries/"${ARCHITECTURE}" \
  --output_graph=tf_files/retrained_graph.pb \
  --output_labels=tf_files/retrained_labels.txt \
  --architecture="${ARCHITECTURE}" \
  --image_dir=tf_files/[Class Set Directory]
  ```

6. Convert the Retrained Graph
```bash
IMAGE_SIZE=224
toco \
  --graph_def_file=tf_files/retrained_graph.pb \
  --input_file=tf_files/retrained_graph.pb \
  --output_file=tf_files/optimized_graph.lite \
  --input_format=TENSORFLOW_GRAPHDEF \
  --output_format=TFLITE \
  --input_shape=1,${IMAGE_SIZE},${IMAGE_SIZE},3 \
  --input_array=input \
  --output_array=final_result \
  --inference_type=FLOAT \
  --input_data_type=FLOAT
  ```

7. Copy the Optimized Graph.lite file and the labels .txt file from the tf_files folder into the Android App’s assets  
```bash
cp tf_files/optimized_graph.lite android/SceneSense/app/src/main/assets/graph.lite 
cp tf_files/retrained_labels.txt android/SceneSense/app/src/main/assets/labels.txt 
```
8. Resync the Gradle (Android Studio)
9. Run the App 

<a name="object" />

### Object Detection Model Instructions
#### Installation

1. Install tensorflow if not already installed using these [instructions](https://www.tensorflow.org/install/) 
2. Clone the tensorflow repo containing the object detection API https://github.com/tensorflow/models
3. Make sure you have the following libraries installed (https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md)
4. Compile Protobuf libraries using the following code

```
# From tensorflow/models/research/
protoc object_detection/protos/*.proto --python_out=.
```

5. Add the libraries to the existing python path

```# From tensorflow/models/research/
export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
```


#### Processing the images
 
1. Draw bounding boxes on target items for each image http://labelme2.csail.mit.edu/Release3.0/index.php
2. Export annotations from xml to csv. Python script available here ___
3. Split images along with annotations into a training set and test set (training set should be about 80% of the images)
3. Convert the annotations to tfrecord using this [file] (https://github.com/datitran/raccoon_dataset/blob/master/test_generate_tfrecord.py) and feeding in the corresponding images and annotations
4. Create a labels map file in this format
```
item {
  id: 1
  name: 'Coffee Cup'
}
```

#### Train the model
1. Download an existing MOBILENET config file from [here] (https://github.com/tensorflow/models/tree/master/research/object_detection/samples/configs) (e.g. ssd_mobilenet_v1_coco.config)
2. Setup the directory structure as follows
```
+data
  -label_map file
  -train TFRecord file
  -eval TFRecord file
+models
  + model
    -pipeline config file
    +train
    +eval
```
3. Customize the config file. Variables `input_path`, `label_map_path` of the `train_input_reader` and `eval_input_reader` should point to the corresponding training and test record files, and the label_map file. The `fine_tune_checkpoint` field should point to the models folder and reference MODEL_NAME.cpkt even though that file is not in the folder

#### Running the training

1. Run the local training job using the following command
```
# From the tensorflow/models/research/ directory
PIPELINE_CONFIG_PATH={path to pipeline config file}
MODEL_DIR={path to model directory}
NUM_TRAIN_STEPS=50000
SAMPLE_1_OF_N_EVAL_EXAMPLES=1
python object_detection/model_main.py \
    --pipeline_config_path=${PIPELINE_CONFIG_PATH} \
    --model_dir=${MODEL_DIR} \
    --num_train_steps=${NUM_TRAIN_STEPS} \
    --sample_1_of_n_eval_examples=$SAMPLE_1_OF_N_EVAL_EXAMPLES \
    --alsologtostderr
```
2. Run tensorboard to show progress for the training and evaluation 
```
tensorboard --logdir=${MODEL_DIR}
```
3. Export the model

## AWS Deployment
**To deploy successfully you must get AWS login credentials from @kippmr**

Installing the AWS Toolkit SDK in Visual Studio allows deployment by the following steps inside Visual Studio:

1. Right click pinpointr in the Solution Explorer -> Publish to the AWS Elastic Beanstalk
2. Use default account profile, Change Region to US East (Ohio)
3. Click "Redeploy to an existing environment" and pinpointr-dev
4. Click "Next" then "Finish"
5. Deployment can be confirmed at http://ec2-18-218-251-46.us-east-2.compute.amazonaws.com

_If for some reason you need to log into aws console, contact @kippmr_