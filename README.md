# tf-data-deployment

Browser demos from Bangkit Academy, done on Coursera. They use TensorFlow.js, a
JavaScript library that runs machine learning models in a web page.

## Status

Two demos do not run as they are. Each of those pages loads a file name that is
not in this repo. The other demo has not been tested.

## Demos

Each demo trains its model in the browser.

| Folder | What it does | State |
|---|---|---|
| [breast-cancer-classification](breast-cancer-classification/) | Learns from two data tables to tell whether a tumor is cancer. | Not tested |
| [fashion-mnist-classifier](fashion-mnist-classifier/) | Learns pictures of clothing. You draw a shape and it names the item. | Does not run |
| [rock-paper-scissors](rock-paper-scissors/) | Learns five hand signs from your webcam: rock, paper, scissors, lizard, Spock. | Does not run |

### Why two demos do not run

| Page | File it loads | File in this repo |
|---|---|---|
| `fashion-mnist.html` | `C1_W2_Assignment.js` | `fashion_mnist_classifier.js` |
| `rpsls.html` | `C1_W4_Assignment.js` | `rock_paper_scissors.js` |

## Open the tumor demo

The page needs a local web server. That is a program on your computer that sends
files to your browser.

```bash
cd breast-cancer-classification
python3 -m http.server
```

Then open `http://localhost:8000/breast_cancer_classification.html`. The page is
empty. Progress shows in the browser console. Model files download when training
ends.

## Model files

`my_model.json` and `my_model.weights.bin` in each demo folder hold a model
saved after training.

[convert-pymodel-to-js](convert-pymodel-to-js/) holds a model built in Python
and converted for TensorFlow.js. It takes a color image of 150 by 150 pixels
and gives one value. No page in this repo uses it.

## Credit and license

Course material belongs to its original authors. Some files carry Google or
TensorFlow copyright notices. Some folders have a `License.txt` file with the
Apache 2.0 license. See [LICENSE](LICENSE).
