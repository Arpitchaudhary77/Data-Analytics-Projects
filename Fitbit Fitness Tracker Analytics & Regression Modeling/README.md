# Fitbit Fitness Tracker Analytics (Adapted Study Project)

This notebook adapts a Polar fitness-analysis notebook to a Fitbit daily activity CSV. It is an adaptation rather than an independently authored model.

## Source and attribution

Original notebook and much of the statistical modeling code: [Sarvesh Kumar Sharma's Polar watch fitness analysis](https://github.com/shsarv/Data-Analytics-Projects-in-python/tree/752c09a7e5da98e6da5ba43e1ee828f6129a746e/polar-watch-fitness-analysis), distributed under the MIT License.

## Changes visible in this version

- Reads a Fitbit daily activity CSV instead of the original Polar export.
- Maps dates, calories, and active minutes into the original notebook's schema.
- Uses rule-based activity labels and synthetic heart-rate values to keep the inherited model pipeline compatible.
- Adjusts the regression fitting configuration and diagnostic code.

## Limitations

Heart-rate values and activity labels are constructed, not observed. The results are exploratory, not validated health predictions. The displayed results have not been independently reproduced during this review.

## Setup

Install dependencies from requirements.txt, provide the Fitbit daily activity CSV, then open Polar.ipynb in Jupyter. Review data paths and assumptions before running.

## Upstream license notice

MIT License

Copyright (c) 2020 Sarvesh Kumar Sharma

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
