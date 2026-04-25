# JEE Advanced 2028 Command Centre

A comprehensive, interactive web-based dashboard designed to help JEE Advanced aspirants organize, track, and optimize their exam preparation journey.

## 🎯 Overview

This is a **dark-themed, feature-rich study dashboard** built with vanilla HTML, CSS, and JavaScript. It provides a unified command center for managing daily tasks, tracking progress across subjects (Physics, Chemistry, Mathematics), and maintaining accountability through various gamification and tracking mechanisms.

Perfect for competitive exam preparation with a focus on consistency, error analysis, and adaptive learning.

## ✨ Key Features

### 📊 Dashboard & Analytics
- **Progress Overview** - Track completion rates across all subjects
- **Streak Tracking** - Monitor daily study consistency with visual streaks
- **Heatmap Visualization** - See your study activity calendar at a glance
- **Performance Metrics** - Real-time statistics on topics, problems solved, and accuracy

### 📝 Daily Mission System
- Create and manage daily study missions
- Assign missions to Physics, Chemistry, or Mathematics
- Track completion status with visual indicators
- Monitor overall progress with animated progress bars

### 📚 Content Organization
- **Topic Mastery Levels** - Track mastery progression (M1, M2, M3, M4)
- **Dependency Unlock Map** - See prerequisites and unlock new topics
- **Subject-wise Breakdown** - Organized tracking per subject
- **Concept Relationships** - Understand topic dependencies

### 🔍 Error Tracking & Analysis
- Log errors by category (Conceptual, Silly, Time Management, Guessing)
- Visual pie charts and bar graphs of error distribution
- Identify weak areas automatically
- Track error trends over time

### 📋 Previous Year Questions (PYQ) Tracker
- Log PYQ attempts with year and difficulty
- Mark questions for redo
- Track accuracy rates
- Visual statistics on completion

### 💪 Weakness Management
- Add and track weak topics by subject
- Priority-based weakness list
- Quick-reference of areas needing improvement
- Delete/manage weak areas after mastery

### 🎮 Gamification Elements
- **XP/Level System** - Earn XP for completing tasks and missions
- **Level Badges** - Unlock visual rewards as you progress
- **Roulette Feature** - Randomly select a weak topic to practice
- **Claim Daily Rewards** - Consistent engagement rewards

### 🌙 Modern UI/UX
- Dark theme optimized for extended study sessions
- Smooth animations and transitions
- Responsive design (desktop and tablet-friendly)
- Accessibility-focused with proper contrast ratios
- Custom fonts: Inter, JetBrains Mono, Space Grotesk

## 🛠️ Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties (CSS variables), Grid, Flexbox, animations
- **Vanilla JavaScript** - No dependencies, lightweight and performant
- **Google Fonts** - Professional typography

## 📦 File Structure

```
jee_dashboard.html  - Single-file application (all HTML, CSS, and JS included)
README.md           - This documentation
```

## 🚀 How to Use

1. **Open the Dashboard**
   - Save `jee_dashboard.html` locally and open in a modern web browser
   - Or host on any web server

2. **Navigate Sections**
   - Click on navigation tabs to switch between different features
   - Each section is optimized for specific preparation needs

3. **Add Daily Missions**
   - Use the "Mission" section to create daily study plans
   - Select subject, enter topic, set target (e.g., "10 problems")
   - Track completion throughout the day

4. **Track Progress**
   - View your overall progress in the main dashboard
   - Check heatmap for consistency visualization
   - Monitor subject-wise performance

5. **Log Performance Data**
   - Record PYQ attempts in the PYQ Tracker
   - Log errors in the Error Log with categorization
   - Add weak topics to track areas needing focus

6. **Manage Weak Areas**
   - Use the Weakness section to maintain a priority list
   - Use Roulette to randomize practice topics
   - Update mastery as you improve

## 🎨 Color Scheme

The dashboard uses a sophisticated color palette:

| Element | Color | Use |
|---------|-------|-----|
| Background | `#080810` | Primary dark background |
| Cards | `#12121f` | Content containers |
| Accent (Gold) | `#e8b84b` | Highlights, active states |
| Physics | `#3db8f5` | Physics-related content |
| Chemistry | `#3dd68c` | Chemistry-related content |
| Mathematics | `#f5833d` | Math-related content |
| Error/Alert | `#e05c5c` | Error states |

## ⚙️ Customization

### Adding New Features
- All styles are in CSS custom properties (`:root`)
- Modify colors by changing CSS variables
- JavaScript sections are clearly commented

### Data Persistence
- Currently, data is stored in browser memory
- For persistent storage, consider adding:
  - LocalStorage integration
  - Cloud sync (Firebase, Supabase)
  - Backend API integration

## 🔐 Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Requires ES6 JavaScript support
- Best performance on desktop and tablets
- Mobile-responsive layout available

## 💡 Tips for Effective Preparation

1. **Daily Consistency** - Log in every day to maintain your streak
2. **Error Analysis** - Regularly review your error log to identify patterns
3. **Weakness Focus** - Prioritize weak areas in your study plan
4. **Topic Mastery** - Progress through mastery levels systematically
5. **PYQ Practice** - Log all PYQ attempts for comprehensive tracking

## 📱 Responsive Breakpoints

- **Desktop**: Full layout with all features
- **Tablet** (≤900px): Adjusted grid columns
- **Mobile** (≤600px): Single column layouts with optimized spacing

## 🔄 Workflow Recommendations

**Daily Routine:**
1. Check streak and current phase
2. Review and create today's missions
3. Track mission completion throughout the day
4. Log any errors or weak areas encountered
5. Review progress metrics

**Weekly Review:**
1. Analyze error patterns
2. Identify recurring weak areas
3. Adjust mastery goals
4. Plan focus areas for next week

**Monthly Check-in:**
1. Review overall progress charts
2. Assess phase transitions
3. Update dependency unlocks
4. Celebrate milestones

## 📄 License

Educational use - Built for JEE Advanced aspirants

## 💬 Notes

- All data is calculated client-side for privacy
- No personal information is collected or transmitted
- Fully functional offline (once loaded)
- Optimized for minimal bandwidth usage

---

**Built with focus on JEE Advanced preparation** | Made for competitive exam warriors 🚀