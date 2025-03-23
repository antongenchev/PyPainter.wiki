### Overview
The entry point of the application is **main.py**, which initializes the PyPainter object. The PyPainter class, located in src/PyPainter.py, serves as the central component that integrates and manages all smaller features and functionalities. Efforts have been made to keep individual features, such as Screenshooter and LayersList, as independent as possible. To achieve this, references to PyPainter should not be passed down; instead signals should be used to propagate events and information upward. In general, direct method calls are used for downward communication, while signals facilitate upward communication.

Two key components of PyPainter are the ZoomableWidget and the ImageProcessor. The ZoomableWidget handles the display of images and drawings, while the ImageProcessor is responsible for editing and rendering. Mouse events on the canvas are intially captured by the ZoomableWidget, which might then forward them to the ImageProcessor. Instead of receiving raw screen coordinates, the ImageProcessor processes mouse events in terms of image coordinates, meaning the ZoomableWidget translates screen positions into corresponding pixel locations on the image before passing them along.

![Untitled Diagram drawio](https://github.com/user-attachments/assets/23ae19b8-805a-46fb-b9c4-124d32ea0c5c)

The UML class diagram above is outdated, but it still illustrates the overall relationship between ImageProcessor and ZoomableWidget. The main application, previously named ScreenshotApp, has since been renamed to PyPainter, with the screenshot functionality extracted into a separate feature.

### ImageProcessor

![uml_layer_list](https://github.com/user-attachments/assets/17dde081-2099-4d52-bd19-a1bdd0220d71)
