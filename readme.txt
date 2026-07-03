# AI Financial Chatbot Prototype

## Overview

This chatbot is a simple prototype developed in Python to answer predefined financial questions about Microsoft, Apple, and Tesla using financial data extracted from SEC 10-K reports.

## Libraries Used

- Python
- pandas

## Predefined Queries

1. What is the total revenue?
2. What is the net income?
3. What is the total assets?
4. What is the cash flow?
5. What is the revenue growth?

## How It Works

The chatbot loads financial data from a CSV file using pandas. It waits for user input and matches the query using if-elif statements. When a predefined question is recognized, it retrieves the requested financial information for the selected company and displays the result.

## Limitations

- Supports only predefined questions.
- Does not understand natural language variations.
- Uses command-line interaction only.
- Cannot answer questions outside the available financial dataset.

## Conclusion

This prototype demonstrates the basic concepts of an AI-powered financial chatbot by combining Python, pandas, and simple decision logic.