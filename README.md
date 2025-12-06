# Computer Vision CCA README details

- Name: Abhinav Singh
- USN: 1BY23AI006
- Subject: BAI505B (Computer Vision)

## Task 5 - Filters as Templates (Template Matching)

This project explores the application of Template Matching in the context of the advertising industry (specifically Logo Detection). The primary goal is to demonstrate how computer vision algorithms can automatically locate a specific brand asset (a logo) within complex, real-world imagery (billboards, social media posts, or street scenes).

### Key Objectives
 - **Pattern Recognition:** utilizing `cv2.matchTemplate` to slide a reference image (template) over a target image to calculate correlation scores.
 - **Robust Detection:** Implementing **Multi-Scale Template Matching** to detect logos even when their size in the photo differs from the original template file.
 - **Edge-Based Matching:** Using Canny Edge Detection to match shapes rather than just pixel colors, making the system more resistant to lighting changes.

---

## Experiments and Implementation

The core script implements the following processing pipeline to simulate an "Ad Monitoring" system:

1. **Image Acquisition:** - Loading a "Scene" image (e.g., a Billboard in a city).
   - Loading a "Template" image (e.g., the official Coca-Cola logo).
   - *Note: The script includes fallback synthetic data generation to ensure execution even without internet access.*

2. **Preprocessing:** - Converting images to Grayscale to focus on intensity rather than color.
   - Applying **Canny Edge Detection** (`cv2.Canny`). This converts both the logo and the scene into "wireframes," allowing the algorithm to match the structure of the text/shape rather than being confused by shadows or color variations.

3. **Multi-Scale Analysis:**
   - A standard template match fails if the logo size doesn't match the scene perfectly.
   - This implementation loops through 20 different scales (from 20% to 150% size), resizing the scene iteratively to find the "best fit" for the template.

4. **Visualization:** - Displays a side-by-side comparison of the Input Logo, the Input Scene, and the Final Detected Bounding Box.

---

## Industry Case Study: Ad Monitoring

This module demonstrates the foundational technology used by companies like **Google Ads** and **Facebook (Meta)** for:

* **Brand Safety:** Automatically detecting if a company's logo appears in inappropriate content.
* **Sponsorship Tracking:** Calculating how many seconds a sponsor's logo appears during a sports broadcast.
* **Counterfeit Detection:** Scanning e-commerce listings for unauthorized use of brand logos.

---

## Discussion & Limitations

While Template Matching is effective for rigid patterns, this project highlights several critical limitations of the "Linear Filter" approach in real-world scenarios:

* **Rotation Intolerance:** The standard template matcher is not rotation-invariant. If the billboard is tilted or the photo is taken at an angle, the pixel grid misalignment causes the match to fail.
* **Scale Costs:** To handle size differences, we must use a computationally expensive loop (Image Pyramid), processing the image multiple times.
* **Occlusion:** If a person or object blocks part of the logo, the correlation score drops significantly, leading to false negatives.
* **Deformation:** It cannot detect logos on curved surfaces (like a t-shirt or mug) effectively compared to feature-based methods like SIFT or Deep Learning (YOLO).
