# WhatsApp Chat Analyzer 📱💬

A comprehensive WhatsApp Chat Analyzer built with Python and Streamlit that provides detailed insights and analytics from your WhatsApp chat exports.

## 🚀 Features

- **📊 Comprehensive Statistics**: Total messages, words, media shared, and links
- **👥 User Analysis**: Individual user activity and participation metrics
- **📈 Timeline Analysis**: Monthly and daily activity patterns
- **⏰ Activity Patterns**: Most active hours, days, and time periods
- **☁️ Word Cloud**: Visual representation of most frequently used words
- **😀 Emoji Analysis**: Most used emojis and emoji statistics
- **🔗 Link Analysis**: Extraction and analysis of shared links
- **📅 Activity Heatmaps**: Visual representation of chat activity over time

## 🛠️ Technologies Used

- **Python 3.x**
- **Streamlit** - Web application framework
- **Pandas** - Data manipulation and analysis
- **Matplotlib & Seaborn** - Data visualization
- **WordCloud** - Word cloud generation
- **URLExtract** - URL extraction from messages
- **Emoji** - Emoji analysis and processing

## 📋 Requirements

```
streamlit
pandas
matplotlib
seaborn
wordcloud
urlextract
emoji==2.15.0
```

## 🚀 Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/shobhit1kapoor-cmyk/WhatsApp-chat-analyzer.git
   cd WhatsApp-chat-analyzer
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   streamlit run app.py
   ```

4. **Open your browser** and navigate to `http://localhost:8501`

## 📱 How to Export WhatsApp Chat

1. Open WhatsApp on your phone
2. Go to the chat you want to analyze
3. Tap on the three dots (⋮) in the top right corner
4. Select "More" → "Export Chat"
5. Choose "Without Media" (recommended for faster processing)
6. Save the exported `.txt` file

## 🎯 Usage

1. **Upload Chat File**: Use the file uploader to select your exported WhatsApp chat file
2. **Select Analysis Type**: Choose between "Overall" analysis or specific user analysis
3. **Select User** (if applicable): Pick a specific user from the dropdown for individual analysis
4. **View Results**: Explore various analytics including:
   - Basic statistics
   - Timeline charts
   - Activity heatmaps
   - Word clouds
   - Emoji analysis
   - Most active users

## 📊 Analytics Features

### Overall Statistics
- Total messages count
- Total words used
- Media messages shared
- Links shared

### Timeline Analysis
- Monthly activity timeline
- Daily activity patterns
- Weekly activity distribution

### User Analysis
- Most active users
- Individual user statistics
- User-specific word clouds and emoji usage

### Visual Analytics
- Interactive charts and graphs
- Word clouds for frequently used terms
- Emoji usage statistics
- Activity heatmaps

## 🔧 File Structure

```
WhatsApp-chat-analyzer/
├── app.py              # Main Streamlit application
├── helper.py           # Helper functions for analysis
├── preprocessor.py     # Data preprocessing functions
├── requirements.txt    # Python dependencies
├── .gitignore         # Git ignore file
├── Procfile           # For Heroku deployment
├── setup.sh           # Setup script for deployment
├── stop_hinglish.txt  # Stop words for text processing
└── README.md          # Project documentation
```

## 🌐 Deployment

This application can be deployed on various platforms:

### Streamlit Cloud
1. Push your code to GitHub
2. Connect your GitHub repository to Streamlit Cloud
3. Deploy with one click

### Heroku
1. Create a Heroku app
2. Connect your GitHub repository
3. Deploy using the included `Procfile` and `setup.sh`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Thanks to the Streamlit team for the amazing framework
- Thanks to all the open-source libraries that made this project possible

## 📞 Contact

For any questions or suggestions, feel free to reach out!

---

**Note**: This application does not store any of your chat data. All analysis is performed locally and your privacy is protected.