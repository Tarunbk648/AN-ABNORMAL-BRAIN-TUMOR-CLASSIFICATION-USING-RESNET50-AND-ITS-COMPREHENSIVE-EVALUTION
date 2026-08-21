# Technologies & Tools Used - Brain Tumor Classification Project

| **Category** | **Technology/Tool** | **Version** | **Purpose** |
|---|---|---|---|
| **Web Framework** | Flask | 2.0.1+ | Web application & API server |
| **Web Framework** | Flask-CORS | 3.0.10+ | Cross-origin resource sharing |
| **Web Framework** | Flask-SocketIO | 5.0.0+ | Real-time server-client communication |
| **Web Framework** | Werkzeug | 2.0.1+ | WSGI utilities & file handling |
| **Deep Learning** | TensorFlow | 2.16.1+ | Core ML framework |
| **Deep Learning** | Keras | Integrated | Neural network API |
| **Deep Learning** | ResNet50 | Pre-trained | CNN architecture for image classification |
| **Image Processing** | OpenCV | 4.5.3.56+ | Image manipulation & preprocessing |
| **Image Processing** | Pillow | 8.2.0+ | Image operations & conversion |
| **Image Processing** | SimpleITK | 2.1.1+ | Medical image processing |
| **Data Processing** | NumPy | 1.21.0+ | Numerical computing & arrays |
| **Data Processing** | Pandas | 1.2.4+ | Data manipulation & analysis |
| **Data Processing** | Scikit-learn | 0.24.2+ | ML utilities & metrics |
| **Visualization** | Matplotlib | 3.4.2+ | 2D plotting & graphs |
| **Visualization** | Seaborn | 0.11.1+ | Statistical visualizations |
| **Visualization** | Plotly | 5.1.0+ | Interactive dashboards |
| **Frontend** | HTML5 | - | Web page markup |
| **Frontend** | CSS3 | - | Styling & responsive design |
| **Frontend** | JavaScript | - | Client-side interactions |
| **Model Format** | HDF5 (.h5) | - | Trained model storage |
| **Data Storage** | Python Dictionary | In-Memory | User history & session storage |

## Key Capabilities

| **Feature** | **Implementation** |
|---|---|
| **Model Type** | Transfer Learning (ResNet50 + Custom Layers) |
| **Input Image Size** | 224×224 pixels |
| **Batch Size** | 32 images |
| **Max Epochs** | 100 |
| **Optimizer** | Adam (Learning Rate: 1e-4) |
| **Data Augmentation** | Rotation, Shift, Shear, Zoom, Flip |
| **Class Balancing** | Weighted loss function |
| **Early Stopping** | Prevents overfitting |
| **Learning Rate Adjustment** | ReduceLROnPlateau callback |
| **Output Classes** | 4 (Glioma, Meningioma, No Tumor, Pituitary) |

## Dataset Structure

| **Dataset** | **Type** | **Classes** | **Purpose** |
|---|---|---|---|
| Cropped_train | Processed Images | 4 classes | Model training |
| Cropped_test | Processed Images | 4 classes | Model validation |
| Training | Raw Images | 4 classes | Original dataset |
| Testing | Raw Images | 4 classes | Original testing data |
| train | Raw Images | 4 classes | Additional training data |

## Data Storage & Persistence

| **Storage Type** | **Technology** | **Usage** |
|---|---|---|
| **In-Memory Storage** | Python Dictionary | User prediction history, session data |
| **Model Storage** | HDF5 (.h5) file | Pre-trained ResNet50 weights |
| **File System** | Static uploads folder | Temporary uploaded images |
| **Chat History** | Python List (In-Memory) | Conversation history (cleared on restart) |

### Notes on Database:
- **NO Database System** - Project uses only Python data structures
- **MySQL.session.sql** file is present but **NOT actively used**
- History stored in Python `user_history` dictionary (ephemeral)
- Comment in code: *"in production, use a proper database"* - suggests future enhancement
- Data is lost on application restart
