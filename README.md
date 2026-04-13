# ✈️ Flight Data Analysis

## 📌 About
An exploratory data analysis (EDA) project analyzing **300,153 flight booking records** from various Indian airlines. Uncovered insights about pricing patterns based on airlines, departure/arrival times, source/destination cities, booking timing, and ticket class.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## 📊 Dataset
- **Total Records:** 300,153 flight bookings
- **Features:** 11 columns including Airline, Flight, Source City, Departure Time, Stops, Arrival Time, Destination City, Class, Duration, Days Left, Price

## 🔍 Analysis Questions Answered

### Q1. What are the airlines and their flight frequencies?
- Identified 6 airlines in the dataset
- Visualized flight count distribution using horizontal bar charts

### Q2. Departure Time & Arrival Time patterns
- Analyzed frequency of flights across different time slots
- Compared departure vs arrival time distributions

### Q3. Source City & Destination City analysis
- Mapped flight volumes across different city pairs
- Identified the busiest routes

### Q4. Does price vary with airlines?
- Compared mean ticket prices across all airlines
- Analyzed pricing differences between Economy and Business class per airline

### Q5. Price variation by departure & arrival time
- Found how ticket prices change based on time of day
- Late-night and early-morning flights showed different pricing trends

### Q6. Price changes with Source & Destination
- Analyzed route-wise pricing patterns
- Identified most expensive and cheapest routes

### Q7. Last-minute booking price impact
- Analyzed how prices change when booking 1-2 days before departure
- Found significant price spikes for last-minute bookings

### Q8. Economy vs Business class pricing
- Compared average prices between Economy and Business class
- Quantified the price difference between both classes

## 📈 Key Insights
- Ticket prices spike significantly when booked 1-2 days before departure
- Business class tickets are substantially more expensive than Economy
- Price varies across airlines even for similar routes
- Time of departure and arrival impacts ticket pricing

## 📂 Project Structure
```
├── airlines_flights_data.csv         # Dataset
├── Flight_Data_Analysis.ipynb        # Jupyter Notebook
└── README.md                         # Project Documentation
```

## 🚀 How to Run
1. Clone this repository
   ```bash
   git clone https://github.com/chiragsddsdc/flight-data-analysis.git
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open the notebook
   ```bash
   jupyter notebook Flight_Data_Analysis.ipynb
   ```

## 📬 Contact
- **Email:** chiragyadav2424@gmail.com
