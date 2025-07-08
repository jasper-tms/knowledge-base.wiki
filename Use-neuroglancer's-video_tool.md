Neuroglancer is the main data visualization tool for electron microscopy connectomics datasets. Users often want to be able to make a pretty video showing some navigation through a sequence of keypoints in a neuroglancer scene. Neuroglancer provides `video_tool.py` that can do this, but I and many others have found it a bit difficult to install and figure out to use, so here's a quick set of instructions.

## Installation
Make a new python virtual environment (conda or virtualenvwrapper or whatever you use), and run

    pip install neuroglancer trio selenium webdriver-manager

Next we have to do an annoying step of changing neuroglancer's selenium to use webdriver-manager to install the correct driver to be able to control your particular version of google chrome. To do this, go to the neuroglancer package source code (which will be located somewhere like `~/.virtualenvs/neuroglancer/lib/python3.12/site-packages/neuroglancer/` if you use virtualenvwrapper, or in your repos folder if you decided to clone neuroglancer from GitHub and install the clone), open up `webdriver.py`, find the line that says         `self.driver = selenium.webdriver.Chrome(options=chrome_options)` and replace it with these two lines:
```python
from webdriver_manager.chrome import ChromeDriverManager
self.driver = selenium.webdriver.Chrome(service=selenium.webdriver.chrome.service.Service(ChromeDriverManager().install()), options=chrome_options)
```
Now when you try to use the video tool, selenium will install and use a driver that matches your version of chrome.

You can test that selenium and webdriver-manager are working properly (independent of neuroglancer's code) by running this little test script:

<details><summary><i>Click to view selenium test script</i></summary>

```python
import selenium.webdriver  # pip install selenium
from webdriver_manager.chrome import ChromeDriverManager  # pip install webdriver-manager

# Set up Chrome options
chrome_options = selenium.webdriver.ChromeOptions()
chrome_options.add_argument("--headless=new")  # Run headless for testing
chrome_options.add_argument("--window-size=1920,1080")  # Set window size for screenshot
# Initialize driver with WebDriver Manager
driver = selenium.webdriver.Chrome(
    service=selenium.webdriver.chrome.service.Service(ChromeDriverManager().install()),
    options=chrome_options
)
print("Navigating to github.com and taking a screenshot...")
driver.get("https://github.com/")
screenshot_path = "github_screenshot.png"
driver.save_screenshot(screenshot_path)
print(f"Screenshot saved as: {screenshot_path}")
```
If that produces a screenshot, then you're good to go.

</details>

## Building your video keypoints file
In some folder where you want to store your files, run the command
```python
~/.virtualenvs/neuroglancer/lib/python3.12/site-packages/neuroglancer/tools/video_tool.py edit keypoints.txt
```
This will print a url like `http://127.0.0.1:57053/v/516ed814bd32d6926aefae62e276c72837026b74/`. Open that in your browser. You should now see a page that looks like this:  
<img width=480 src=https://github.com/user-attachments/assets/c40af5de-1fdb-4a25-b833-8b6466db5f42>

You can now add the data layers you want to this neuroglancer scene, set up the views you want to be keypoints of your video, and use the key commands described at the bottom of the screen to build a keypoints file that has the keypoint scene links and the time intervals that you want the video to take to transition between them. Once you've pressed k a few times to add a few different keypoints, you should now have a text file named `keypoints.txt` containing something that looks like:
```
https://neuroglancer-demo.appspot.com#!%7B%22layout%22:%224panel%22%7D
4
https://neuroglancer-demo.appspot.com#!%7B%22layout%22:%224panel%22%7D
2
https://neuroglancer-demo.appspot.com#!%7B%22layout%22:%224panel%22%7D
6
```
which is a series of links with transition times (in seconds) between them.

## Run the video tool in rendering mode
Now you can render your video frames and then turn them into a video file:
```bash
#!/bin/sh
mkdir -p frames
rm frames/*png

if [ "$1" ]; then
    keypoints_file="$1"
else
    keypoints_file=keypoints.txt
fi

python $VIRTUAL_ENV/lib/python*/site-packages/neuroglancer/tool/video_tool.py render \
    -f 20 --hide-axis-lines --width 1600 --height 900 \
    keypoints.txt frames/
if [ "$?" -ne 0 ]; then
    echo "Error during rendering frames"
    exit 1
fi

ffmpeg -y -r 20 -i frames/%07d.png -pix_fmt yuv420p neuroglancer_video.mp4
```
And voila, you have your first draft of a video. You can now tinker with the keypoints and the transition timings either by running the `edit` command again or by directly modifying your keypoints file, and tinker with any video settings like fps and video dimensions via the values in the script above