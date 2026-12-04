# Predicting hotel booking cancelling based on real life data
### Authors: Markus Kaljumäe, Mattias Reimand, Tormi Tartes
---
Our goal is to find the probability that a booking will be canceled, based on collected data. This data comes from [Kaggle](https://www.kaggle.com/datasets/mathsian/hotel-bookings?select=hotel_bookings.csv)
and the used table is hotel_bookings.csv. Also given is an article, from where the data is derived from. notebook.ipynb contains everything done along the project. <br>
Our motivation is to create our first data science project that can help hotels predict cancellations. <br>


## How to replicate our research

**Requirements:** Python 3.10+ and Git.

1. **Clone the repository**
   ```bash
   git clone https://github.com/kaljumae/ids-hotel.git
   cd ids-hotel
   ```

2. **Install the dependencies**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
   (If you use Anaconda, all of these are already installed.)

   
4. **Get the data**
   Download `hotel_bookings.csv` from [Kaggle](https://www.kaggle.com/datasets/mathsian/hotel-bookings?select=hotel_bookings.csv) and place it in the `data/` folder:
   ```
   data/hotel_bookings.csv
   ```

5. **Run the analysis - open the notebook file**
   ```bash
   jupyter notebook notebook.ipynb
   ```
   Then choose **Kernel → Restart & Run All**. The notebook runs top to bottom in a few minutes and reproduces every table and figure.


All models use `random_state=1`, so the results are identical on every run.