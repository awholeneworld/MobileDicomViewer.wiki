# Mobile DICOM Viewer (Java)


    public void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_dicom_view);
        .
        .
        .
        // First thing: Load the Imebra library
        System.loadLibrary("imebra_lib");

        // Set the size of image to draw
        CodecFactory.setMaximumImageSize(8000, 8000);
        .
        .
        .
    }


# XNAT (Python)