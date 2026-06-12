# 🎮 Campus Quest Analyzer

An interactive web application that transforms data structures and algorithms into an engaging, gamified learning experience set on a college campus.

## 🌟 Features

### 1. **Enrollment Gate** 🎓
- **Data Structure:** Binary Search Tree (BST)
- **Gameplay:** Enter your Student ID to verify access
- **Visualization:** Watch the tree structure and see the search path highlighted
- **Learning Goal:** Understand how BSTs efficiently search data in O(log n) time
- **Sample IDs:** 20, 30, 40, 50, 60, 70, 80

### 2. **Campus Explorer** 🏫
- **Data Structure:** Graph with Depth-First Search (DFS) & Breadth-First Search (BFS)
- **Gameplay:** Choose between DFS or BFS traversal to explore campus buildings
- **Buildings:** Main Gate, Library, Cafeteria, Gym, Science Hall, Admin Building
- **Visualization:** Animated graph showing visited nodes and traversal order
- **Learning Goal:** Understand the differences between DFS and BFS traversal algorithms
- **Interactive Log:** Real-time log of visited locations

### 3. **Academic Arena** 📊
- **Data Structure:** Arrays with Sorting Algorithms
- **Algorithms:** Bubble Sort & Selection Sort
- **Gameplay:** Sort student grades to reveal a leaderboard
- **Input:** Custom grades and student names
- **Visualization:** Animated bar chart showing the sorting process
- **Learning Goal:** Compare sorting algorithm efficiency and understand their mechanics
- **Leaderboard:** Display final rankings with medals (🥇🥈🥉)

### 4. **Quest Hub** 🗺️
- **Main Menu:** Game-like interface for accessing all modules
- **Quest Cards:** Visual cards for each interactive module
- **Progression:** Track achievements and progress across all quests
- **Narrative:** Immersive storytelling prompts to enhance engagement

## 🎯 Achievement System

Unlock achievements by completing challenges:
- 🎯 **First Quest** - Complete your first search in Enrollment Gate
- 🗺️ **Campus Explorer** - Complete both DFS and BFS tours
- 🏆 **Sorting Master** - Try both sorting algorithms
- ⭐ **Perfect Grade** - Successfully sort a complete grade list
- ⚡ **Quick Solver** - Find a student ID in under 5 seconds

## 🎨 Design Features with Enhanced Text Effects

### Visual Design
- **Modern Gradient UI:** Purple and pink gradients create an engaging atmosphere
- **Interactive Cards:** Hover effects and animations for all interactive elements
- **Smooth Transitions:** Fade-in and slide animations between modules
- **Responsive Layout:** Works seamlessly on desktop and tablet devices
- **Gamified Visuals:** Progress bars, animated arrows, and achievement notifications

### Text Display Effects
- **Typewriter Animation:** Characters appear one-by-one with staggered timing
- **Word-by-Word Fade:** Narrative text fades in word-by-word for drama
- **Glow Pulse Effect:** Welcome banner text glows with color transitions
- **Bounce Animation:** Icons bounce to draw attention
- **Smooth Transitions:** All text elements fade and slide smoothly

### User Experience
- **Narrative Prompts:** Story-driven text to enhance immersion
  - "You stand at a magnificent campus." (typewriter animation)
  - "Each building holds secrets of data structures..." (word fade animation)
  - "Will you rise to the challenge?" (glowing text)
- **Real-time Feedback:** Instant visual and textual responses
- **Clear Instructions:** Each module includes detailed explanations
- **Easy Navigation:** Simple back button and home navigation

## 🚀 Getting Started

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/aj-santos-lgrsl/CampusQuestWebApp.git
   cd CampusQuestWebApp
   ```

2. Open `index.html` in your web browser or serve with a local server:
   ```bash
   python -m http.server 8000
   # or
   npx http-server
   ```

### Usage
1. Open the application in your browser
2. Enjoy the animated welcoming messages
3. Select a quest from the Quest Hub main menu
4. Follow the on-screen instructions for each module
5. Check your progress in the Achievements section

## 📁 Project Structure

```
CampusQuestWebApp/
├── index.html          # Main HTML structure
├── styles.css          # Complete styling and animations
├── script.js           # All interactive functionality
└── README.md           # This file
```

## 🧠 Learning Outcomes

After completing Campus Quest Analyzer, users will understand:

### Binary Search Trees
- How BSTs organize data hierarchically
- Search efficiency (O(log n) average case)
- Tree traversal and visualization
- Real-world applications in database indexing

### Graph Theory
- Graph representation as adjacency lists
- DFS algorithm and its recursive nature
- BFS algorithm and queue-based traversal
- Practical differences between search strategies

### Sorting Algorithms
- Bubble Sort mechanics (O(n²) time complexity)
- Selection Sort mechanism and efficiency
- Comparison of algorithm performance
- Visualization of algorithm steps

### Web Development
- Interactive HTML5 Canvas graphics
- CSS animations and transitions
- JavaScript async/await for smooth animations
- Event-driven programming patterns

## 🎮 Example Workflows

### Enrollment Gate
1. Enter a valid student ID (20-80)
2. View the search result and path taken
3. Try an invalid ID to see access denied
4. Unlock the "Quick Solver" achievement

### Campus Explorer
1. Click "DFS Tour" to explore using depth-first search
2. Watch buildings light up as they're visited
3. Switch to "BFS Tour" to compare algorithms
4. Unlock the "Campus Explorer" achievement

### Academic Arena
1. Enter grades and student names
2. Choose "Bubble Sort" to sort step-by-step
3. Watch the leaderboard populate
4. Try "Selection Sort" to compare algorithms

## 🛠️ Technologies Used

- **HTML5:** Semantic structure and Canvas API
- **CSS3:** Gradients, animations, flexbox, and grid layouts
- **JavaScript ES6+:** Classes, async/await, arrow functions
- **Canvas API:** Real-time graph and visualization rendering

## ✨ Text Animation Features

### Character Typewriter Effect
- Each character appears individually with smooth slide and fade
- Perfect for welcoming messages
- Customizable delays for staggered timing

### Word Fade Animation
- Words appear with scale transform (starts small, grows to normal)
- Great for narrative lore text
- Sequential delay for dramatic effect

### Glow Pulse Effect
- Text shadow animates between colors
- Creates emphasis and visual interest
- Infinite loop for continuous engagement

## 🎯 Future Enhancements

- [ ] Add more data structures (Heaps, Hash Tables, Linked Lists)
- [ ] Implement difficulty levels
- [ ] Add leaderboard persistence (LocalStorage)
- [ ] Create coding challenges
- [ ] Add sound effects and background music
- [ ] Implement multiplayer quests
- [ ] Add more sorting algorithms (Merge Sort, Quick Sort)
- [ ] Create tutorial mode with guided walkthroughs
- [ ] Add more text animation effects

## 📝 Author

**AJ Santos**  
Repository: [CampusQuestWebApp](https://github.com/aj-santos-lgrsl/CampusQuestWebApp)

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests for any improvements.

## 📧 Contact & Feedback

Have suggestions or found a bug? Open an issue on GitHub or reach out directly.

---

**Happy Learning! 🎓 May your algorithms be efficient and your grades be sorted! 📊**