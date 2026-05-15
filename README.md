# Road Traffic Sensor Data Management System (C++)

## Overview
This project is a C++ based data management and analytics system designed to process and analyze road traffic sensor data from a CSV file. It uses multiple custom-built data structures to efficiently store, search, filter, and rank road station records based on various attributes such as distance to intersection, road type, and classification.

The system demonstrates strong implementation of core Data Structures and Algorithms concepts in a real-world dataset context.

---

## Features

- Custom implementation of:
  - Doubly Linked List (primary data storage)
  - Binary Search Tree (BST) for fast search and min/max queries
  - Priority Queue for distance-based ranking
  - Stack for tracking recent and permanent stations

- CSV file parsing and data ingestion
- Search stations by:
  - Road name
  - Intersection distance
  - Classification (Local / Regional / State)
- Range-based filtering and deletion operations
- Top-N closest stations using priority queue
- Min/Max distance retrieval using BST
- CLI-based interactive menu system

---

## Data Structures Used

- **Doubly Linked List** → Stores all station records sequentially  
- **Binary Search Tree (BST)** → Efficient search by intersection distance  
- **Priority Queue** → Sorted retrieval based on distance (closest first)  
- **Stack** → Tracks recently added and permanent stations  

---

## Tech Stack

- Language: C++
- Concepts: Data Structures, File Handling, Algorithms
- Input: CSV dataset

---

## How It Works

1. The program reads data from a CSV file (`road-traffic-sensor-data.csv`)
2. Each record is converted into a `Station` object
3. The station is inserted into multiple data structures simultaneously:
   - Linked List (main storage)
   - BST (for search)
   - Priority Queue (for sorting by distance)
   - Stack (for recent/permanent tracking)
4. User interacts via a menu-driven CLI to perform operations

---

## Menu Options

- View all stations  
- Filter stations by distance  
- Delete stations below a threshold  
- View stations by classification  
- View permanent stations  
- View recently added stations  
- View stations sorted by distance  
- Search by road name  
- Find stations at intersections  
- Get min/max distance stations (BST)  
- Search station by exact distance  

---

## Project Structure


main.cpp # Core implementation
road-traffic-sensor-data.csv # Input dataset


---

## Key Learning Outcomes

- Deep understanding of core data structures
- Practical implementation of BST, stacks, and priority queues
- File handling and CSV parsing in C++
- Multi-structure data representation of a single dataset
- Designing CLI-based interactive systems

---

## Future Improvements

- Add GUI using Java Swing or Qt
- Replace manual PQ with heap-based implementation
- Add database (SQLite) instead of CSV
- Add graphical analytics dashboard
- Optimize deletion in linked list with structure sync

---

## Author

**Sofia**  
Computer Science Student  
Data Structures & Algorithms Project
