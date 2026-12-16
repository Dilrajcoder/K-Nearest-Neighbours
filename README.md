# K-Nearest-Neighbours

import csv
import math

# Load dataset
data = []

filename = input("Enter CSV filename: ")

with open(filename, "r") as file:
    reader = csv.DictReader(file)

    for row in reader:
        features = [
            float(row["SepalLengthCm"]),
            float(row["SepalWidthCm"]),
            float(row["PetalLengthCm"]),
            float(row["PetalWidthCm"])
        ]
        species = row["Species"]
        data.append([features, species])

# Enter value of K
k = int(input("Enter value of k: "))

# Enter new flower measurements
new_flower = []
print("Enter flower measurements:")

new_flower.append(float(input("Sepal length: ")))
new_flower.append(float(input("Sepal width: ")))
new_flower.append(float(input("Petal length: ")))
new_flower.append(float(input("Petal width: ")))

# Calculate distances
distances = []

for features, species in data:
    distance = 0

    for i in range(4):
        distance += (features[i] - new_flower[i]) ** 2

    distance = math.sqrt(distance)
    distances.append([distance, species])

# Sort distances
distances.sort()

# Select K nearest neighbors
neighbors = distances[:k]

# Count votes
votes = {}

for distance, species in neighbors:
    if species in votes:
        votes[species] += 1
    else:
        votes[species] = 1

# Find species with maximum votes
prediction = max(votes, key=votes.get)

print("Predicted species:", prediction)
