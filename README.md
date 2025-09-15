import requests
from bs4 import BeautifulSoup
import csv

# OLX car cover search URL
url = "https://www.olx.in/items/q-car-cover"

headers = {
    "User-Agent": "Mozilla/5.0"
}

response = requests.get(url, headers=headers)
soup = BeautifulSoup(response.text, 'html.parser')

items = []
for listing in soup.find_all('li', class_='EIR5N'):
    title = listing.find('span', class_='_2tW1I').text if listing.find('span', class_='_2tW1I') else ''
    price = listing.find('span', class_='_89yzn').text if listing.find('span', class_='_89yzn') else ''
    location = listing.find('span', class_='tjgMj').text if listing.find('span', class_='tjgMj') else ''
    items.append([title, price, location])

# Write to CSV
with open('car_cover_listings.csv', 'w', newline='', encoding='utf-8') as file:
    writer = csv.writer(file)
    writer.writerow(['Title', 'Price', 'Location'])
    writer.writerows(items)

print("Results saved in car_cover_listings.csv")
