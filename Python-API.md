# Definition of constant

```python
MULTITHREAD_AUTO = 0
ENVIRONMENT_AUTO = -1

PROFILE_DISABLE = 0
PROFILE_AVERAGE = 1

IMAGE_FORMAT_RGBA = 0x00
IMAGE_FORMAT_BGRA = 0x01

IMAGE_FORMAT_RGBA_B2T = 0x10
IMAGE_FORMAT_BGRA_B2T = 0x11

NETWORK_IMAGE_FORMAT_BGR = 0
NETWORK_IMAGE_FORMAT_RGB = 1
NETWORK_IMAGE_FORMAT_GRAY = 2

NETWORK_IMAGE_CHANNEL_FIRST = 0
NETWORK_IMAGE_CHANNEL_LAST  = 1

NETWORK_IMAGE_RANGE_U_INT8 = 0  #    0 .. 255
NETWORK_IMAGE_RANGE_S_INT8 = 1  # -128 .. 127
NETWORK_IMAGE_RANGE_U_FP32 = 2  #  0.0 .. 1.0
NETWORK_IMAGE_RANGE_S_FP32 = 3  # -1.0 .. 1.0 

DETECTOR_ALGORITHM_YOLOV1 = 0
DETECTOR_ALGORITHM_YOLOV2 = 1

DETECTOR_FLAG_NORMAL = 0
```

# Definition of data structure
```python
Environment = namedtuple("Environment", ["id", "type", "name", "backend", "props"])
DetectorObject = namedtuple("DetectorObject", ["category", "prob", "x", "y", "w", "h"])
ClassifierClass = namedtuple("ClassifierClass", ["category", "prob"])
```

# API wrapper (common in library module)

```python
def set_temporary_cache_path(path) :
    """ set system cache path.
    for now, this function only affects the android environment.
    """

def get_environment_count() : 
    """ get available environments count.
    
    Returns
    -------
    int
        available execution environments count
    
    See Also
    ----------
    get_environmnet()
    """

def get_environment(idx) :
    """ get environment detail.
    
    Parameters
    ----------
    idx : int
        env_id. 0 to (get_environment_count()-1).

    Returns
    -------
    namedtuple("Environment")
        execution environment detail.
        id : int, used for create() function's env_id argument.
        type : str, one of the following :
            'CPU', 'BLAS', 'GPU'
        name : str, detail description of execution environment.
        backend : str, one of the following :
            'NONE', 'AMP', 'CUDA', 'MPS', 'RENDERSCRIPT', 'OPENCL'
        props : str, one of the following :
            'NORMAL', 'LOWPOWER'
    
    See Also
    ----------
    get_environment_count()
    """

def get_version() : 
    """ get version string of ailia library.
    
    Returns
    -------
    str 
        version string.
    """

def get_gpu_environment_id() : 
    """ utility function to get GPU execution environment.
    
    Returns
    -------
    int 
        first env_id of GPU execution environment.

    Note
    -------
        if there were no GPU execution environment, this function
        returns ENVIRONMENT_AUTO(-1).
    """
```
# Predict API

```python
class Net :
    """ wrapper class for ailia network model instance 
    """

    def __init__(self, stream_path, weight_path, env_id=ENVIRONMENT_AUTO, num_thread=MULTITHREAD_AUTO) :
        """ constructor of ailia network model instance. 
        
        Parameters
        ----------
        stream_path : str, 
            network model file path (ex. "foobar.prototxt")
        weight_path : str, 
            network weight file path (ex. "foobar.caffemodel")
        env_id : int, optional, default:ENVIRONMENT_AUTO(-1)
            environment id of ailia excecution.
            To retrieve env_id value, use
                get_environment_count() / get_environment() pair
            or 
                get_gpu_environment_id() .
        num_thread : int, optional, default: MULTITHREAD_AUTO(0)
            number of threads.
            valid values:
                MULTITHREAD_AUTO=0 [means systems's logical processor count], 
                1 to 32.
        """

    def __del__(self) :
        """ destructor of ailia network model instance. """

    def get_input_shape(self) :
        """ get input blob shape. 
        
        Returns
        -------
        tuple of ints
            input blob shape. (same as numpy's shape)
        """

    def get_output_shape(self) : 
        """ get output blob shape. 
        
        Returns
        -------
        tuple of ints
            output blob shape. (same as numpy's shape)
        """

    def set_input_shape(self, shape) :
        """ change input blob shape.
        
        Parameters
        ----------
        shape : tuple of ints
            new input layer shape.
        """

    def predict(self, input, output=None) :
        """ run ailia network model.
        
        Parameters
        ----------
        input : numpy.ndarray
            input blob data.
            requirements : 
                input.shape is the same as a.get_input_shape() .
        output : numpy.ndarray, optional
            output blob buffer. (for the performance freak)
            if used, ailia doesn't create new output buffer every call.
            requirements :
                output.dtype is numpy.float32 . 
                output.flags['C_CONTIGUOUS'] is True .
                output.shape is the same as a.get_output_shape() .
        
        Returns
        -------
        numpy.ndarray
            output blob data.
        """

    def get_blob_count(self) :
        """ get blob count.

        Returns
        -------
        int 
            blob count.
        """

    def get_blob_shape(self, idx) : 
        """ get the shape of the blob specified by idx.
        
        Parameters
        ----------
        idx : int
            blob index. 
            valid values : range(0, a.get_blob_count()) .
        
        Returns
        -------
        tuple of ints
            blob shape.
        """

    def get_blob_name(self, idx) :
        """ get the name of the blob specified by idx.
        
        Parameters
        ----------
        idx : int
            blob index. 
            valid values : range(0, a.get_blob_count()) .
        
        Returns
        -------
        str
            blob name.
        """

    def get_blob_data(self, idx, buffer=None) :
        """ get the data of the blob specified by idx.
        
        Parameters
        ----------
        idx : int
            blob index. 
            valid values : range(0, a.get_blob_count()) .
        buffer : numpy.ndarray, optional
            output blob buffer. (for the performance freak)
            if used, ailia doesn't create new output buffer every call.
            requirements :
                buffer.dtype is numpy.float32 . 
                buffer.flags['C_CONTIGUOUS'] is True .
                buffer.shape is the same as a.get_blob_shape(idx) .
        
        Returns
        -------
        numpy.ndarray
            output blob data.
        """

    def find_blob_index_by_name(self, name) :
        """ retrieve blob index by name.
        
        Parameters
        ----------
        name : str
            blob name. 
        
        Returns
        -------
        int 
            blob index.
        """

    def get_summary(self) :
        """ get, as a string, a summary of all layers and blobs.
        
        Returns
        -------
        str 
            summary string.
        """

    def set_input_blob_data(self, input, idx) :
        """ set input blob data. (for multiple input network model)
        
        Parameters
        ----------
        input : numpy.ndarray
            input data.
            requirements :
                input.shape is the same as a.get_blob_shape(idx) .
        idx : int 
            blob index.
            valid values : range(0, a.get_blob_count())
    
        See Also
        ----------
        update()
        """

    def set_input_blob_shape(self, shape, idx) :
        """ set input blob shape. (for multiple input network model)
        
        Parameters
        ----------
        shape : tuple of ints
            new input blob shape.
        idx : int 
            blob index.
            valid values : range(0, a.get_blob_count())
    
        See Also
        ----------
        update()
        """

    def update(self) :
        """ run ailia network model with pre stored input data.
    
        using with a.set_input_blob_data() / a.get_blob_data()
        ex.
            # set input [A]
            idx = a.find_blob_index_by_name(net, "input_a")
            a.set_input_blob_data(data_a, idx)
            # set other input [B]
            idx = a.find_blob_index_by_name(net, "input_b")
            a.set_input_blob_data(data_b, idx)
            # run ailia network model
            a.update(t)
            # get result
            idx = a.find_blob_index_by_name("output")
            data = a.get_blob_data(idx)
        """

    def get_selected_environment(self) :
        """ get current execution environment.
        
        Returns
        -------
        namedtuple("Environment")
            id : int, used for create() function's env_id argument.
            type : str, one of the following :
                'CPU', 'BLAS', 'GPU'
            name : str, detail description of execution environment.
            backend : str, one of the following :
                'NONE', 'AMP', 'CUDA', 'MPS', 'RENDERSCRIPT', 'OPENCL'
            props : str, one of the following :
                'NORMAL', 'LOWPOWER'
        """

    def get_error_detail(self) :
        """ get error detail.
        
        Returns
        -------
        str 
            error detail.
        """

    def set_profile_mode(self, mode=PROFILE_AVERAGE) : 
        """ change profile mode.
        
        Parameters
        ----------
        mode : int, optional, default=PROFILE_AVERAGE(1)
            valid values:
                PROFILE_DISABLE(0)
                PROFILE_AVERAGE(1)
        """
```

# Detector API

```python
class Detector(Net) : 
    """ wrapper class for ailia object detector (YOLO style) instance
    """

    def __init__(
        self, 
        stream_path,
        weight_path,
        category_count,
        env_id=ENVIRONMENT_AUTO,
        num_thread=MULTITHREAD_AUTO,
        format=NETWORK_IMAGE_FORMAT_RGB, 
        channel=NETWORK_IMAGE_CHANNEL_FIRST, 
        range=NETWORK_IMAGE_RANGE_S_FP32, 
        algorithm=DETECTOR_ALGORITHM_YOLOV1, 
        flags=DETECTOR_FLAG_NORMAL ) :
        """ constructor of ailia object detector instance.

        Parameters
        ----------
        stream_path : str, 
            network model file path (ex. "foobar.prototxt")
        weight_path : str, 
            network weight file path (ex. "foobar.caffemodel")
        category_count : int
            use same value as model training time.
        env_id : int, optional, default:ENVIRONMENT_AUTO(-1)
            environment id of ailia excecution.
            To retrieve env_id value, use
                get_environment_count() / get_environment() pair
            or 
                get_gpu_environment_id() .
        num_thread : int, optional, default: MULTITHREAD_AUTO(0)
            number of threads.
            valid values:
                MULTITHREAD_AUTO=0 [means systems's logical processor count], 
                1 to 32.
        format : int, optional, default=NETWORK_IMAGE_FORMAT_RGB(1)
        channel : int, optional, default=NETWORK_IMAGE_CHANNEL_FIRST(0)
        range : int, optional, default=NETWORK_IMAGE_RANGE_S_FP32(3)
            use network model's expected input data format.
        algorithm : int, optional, default=DETECTOR_ALGORITHM_YOLOV1(0)
            algorithm selector, use 
                DETECTOR_ALGORITHM_YOLOV1(0) 
            or 
                DETECTOR_ALGORITHM_YOLOV2(1) .
        flags : int, optional, default=DETECTOR_FLAGS_NORMAL(0)
            reserved for future use.
        """

    def __del__(self) : 
        """ destructor of ailia object detector instance. """

    def compute(self, image, threshold, iou) :
        """ run the ailia object detector with a input image.

        Parameters
        ----------
        image : numpy.ndarray
            input image data. expect a result of cv2.imread(img_path, cv2.IMREAD_UNCHANGED) .
        threshold : float
            object recognition threshold. 
            an object whose probability is less than the threshold is undetected.
        iou : float
            intersection over union threshold, used for non-maximum suppression.
        """

    def get_object_count(self) : 
        """ get detected object count. 

        Returns
        -------
        int
            number of objects.
        """

    def get_object(self, idx) : 
        """ get a detected object detail specified by idx.

        Parameters 
        ----------
        idx : int
            object index. 
            vaild values : range(0, a.get_object_count())
        
        Returns
        -------
        namedtuple("DetectedObject")
            category : int, object category index.
            prob : float, object probability.
            x : float, object rectangle's top-left x coordinate.
            y : float, object rectangle's top-left y coordinate.
            w : float, object rectangle's width.
            h : float, object rectangle's height.
        """

    def set_anchors(self, data) :
        """ set extra data for YOLOv2 models.

        Parameters 
        ----------
        data : numpy.ndarray
            extra data. anchors or biasis, etc.
        """
```

# Classifier API

```python
class Classifier(Net) : 
    """ wrapper class for ailia image classifier instance
    """

    def __init__(
        self,
        stream_path,
        weight_path,
        env_id=ENVIRONMENT_AUTO,
        num_thread=MULTITHREAD_AUTO,
        format=NETWORK_IMAGE_FORMAT_BGR, 
        channel=NETWORK_IMAGE_CHANNEL_FIRST, 
        range=NETWORK_IMAGE_RANGE_S_FP32 ) :
        """ constructor of ailia image classifier instance.

        Parameters
        ----------
        stream_path : str, 
            network model file path (ex. "foobar.prototxt")
        weight_path : str, 
            network weight file path (ex. "foobar.caffemodel")
        env_id : int, optional, default:ENVIRONMENT_AUTO(-1)
            environment id of ailia excecution.
            To retrieve env_id value, use
                get_environment_count() / get_environment() pair
            or 
                get_gpu_environment_id() .
        num_thread : int, optional, default: MULTITHREAD_AUTO(0)
            number of threads.
            valid values:
                MULTITHREAD_AUTO=0 [means systems's logical processor count], 
                1 to 32.
        format : int, optional, default=NETWORK_IMAGE_FORMAT_BGR(0)
        channel : int, optional, default=NETWORK_IMAGE_CHANNEL_FIRST(0)
        range : int, optional, default=NETWORK_IMAGE_RANGE_S_FP32(3)
            use network model's expected input data format.
        """

    def __del__(self) :
        """ destructor of ailia object detector instance. """

    def compute(self, image, max_class_count=1) : 
        """ run the ailia image classifier with a input image.

        Parameters
        ----------
        image : numpy.ndarray
            input image data. expect a result of cv2.imread(img_path, cv2.IMREAD_UNCHANGED) .
        max_class_count : int, optional, default=1
            maximum number of listed classes. 
            finds N classes in decending order of probability.
        """

    def get_class_count(self) : 
        """ get listed classes count. 

        Returns
        -------
        int
            number of classes.
        """

    def get_class(self, idx) : 
        """ get a class information specified by idx.

        Parameters 
        ----------
        idx : int
            class index. 
            vaild values : range(0, a.get_class_count())
        
        Returns
        -------
        namedtuple("ClassifierClass")
            category : int, class category index.
            prob : float, class probability.
        """
```