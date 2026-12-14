# vendor-performance-analytics-for-wholesale-retail
End-to-end wholesale retail analytics across 2.8M+ records and 127 vendors using SQL, Python, and Power BI to uncover profitability drivers and optimize vendor strategy.

# Why I Built This

In wholesale retail, it's easy to assume that the vendors you buy the most from are your best partners. In reality, high volume doesn't always mean high profit. Without a clear way to compare suppliers side by side, businesses end up tying up cash in slow-moving stock or sticking with low-margin vendors. I wanted to build a practical way to track vendor performance and turn millions of messy rows into clear next steps.

# Tools Used

• SQL: Pulled, joined, and aggregated the multi-million-row transaction tables.
• Python (Pandas, NumPy): Cleaned messy entries, handled outliers, ran exploratory analysis, and calculated custom vendor KPIs.
• Power BI: Built an interactive dashboard so users can filter by vendor, category, and timeframe to spot trends at a glance.

# How I Approached It

1. Cleaning the Data: Standardized over 2.8 million records in SQL and Python—fixing missing values, duplicate rows, and inconsistent vendor IDs so the numbers could be trusted.
2. Defining What Matters: Calculated core metrics for every vendor, including total sales, gross profit margin, order frequency, average order value, and overall revenue share.
3. Comparing Vendors: Ranked all 127 vendors to separate consistent, high-margin partners from high-volume, low-profit suppliers.
4. Building the Dashboard: Designed a Power BI report focused on quick visual comparisons rather than cluttered tables.

# Key Takeaways & Recommendations

• A Few Vendors Drive Most of the Profit: Revenue and gross profit are heavily concentrated among a small group of top vendors. Prioritizing stronger contract terms and bulk incentives with these partners protects the core business.
• High Volume Doesn't Mean High Margin: Several frequently used vendors brought in strong sales numbers but weak net margins. These are prime candidates for pricing renegotiations or trimming underperforming products.
• Smarter Stocking Around Demand: Tracking purchasing patterns highlighted clear seasonal spikes, giving purchasing teams a better window to stock up early and avoid stockouts.

# What's Inside

• /sql – Queries used for extracting and summarizing the raw data.
• /python – Notebooks and scripts for data cleaning and analysis.
• /dashboard – The Power BI (.pbix) file along with dashboard screenshots.
