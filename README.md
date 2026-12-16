# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

- **Live app:** https://snapinventor-jjagrk83sacwcvfveiappju.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**

Ans: When testing confidence thresholds at 0.35 and 1.00, a clear contrast emerges: a 0.35 threshold detects objects such as chairs, books, TVs, keyboards, and potted plants, whereas a 1.00 threshold filters out all detections and results in an empty inventory.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**

   Ans: This behavior is managed by the filter_predictions() function, which filters out any detections with a confidence score below the specified threshold.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   Ans: An overly low threshold introduces false detections into the inventory, whereas an overly high threshold misses real objects. In either case, the resulting inventory records will be inaccurate.
   
