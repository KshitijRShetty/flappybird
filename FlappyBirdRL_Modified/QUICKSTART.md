# Quick Start Guide

## ⚡ Get Started in 3 Steps

### Step 1: Install Dependencies
Open a terminal/command prompt and run:
```bash
pip install numpy matplotlib torch pillow opencv-python ipython jupyter
```

### Step 2: Open the Notebook
```bash
cd FlappyBirdRL_Modified
jupyter notebook FlappyBird_DQN.ipynb
```

### Step 3: Run All Cells
In Jupyter Notebook:
- Click "Cell" → "Run All"
- Or press Shift+Enter on each cell

That's it! Training will start automatically with live visualization.

---

## 🎮 What You'll See

### During Training
- **Top Left Graph**: Score progression over episodes
- **Top Right Graph**: Training loss (should decrease)
- **Bottom Left Graph**: Epsilon decay (exploration rate)
- **Bottom Right**: Live game rendering

### Expected Timeline
- **0-5 minutes**: Setup and initial exploration
- **5-15 minutes**: Agent starts learning to pass pipes
- **15-30 minutes**: Consistent performance improvement
- **30+ minutes**: Near-optimal play

---

## 📊 Key Metrics to Watch

✅ **Score increasing**: Agent is learning  
✅ **Loss decreasing**: Network is converging  
✅ **Epsilon decaying**: Exploring less, exploiting more  
❌ **Score stagnant**: May need more episodes or tuning  

---

## 🛠️ Common Issues

### "Module not found"
```bash
pip install [missing_module]
```

### "Kernel died" 
Reduce `episodes` to 200 in cell 7:
```python
trained_agent, history = train_agent(episodes=200, render_every=25)
```

### Training too slow
Increase `render_every` to 100:
```python
trained_agent, history = train_agent(episodes=500, render_every=100)
```

---

## 🎯 Next Steps

After training completes:

1. **Watch your agent play**: Run cell 9
2. **View statistics**: Run cell 8
3. **Save your model**: Already auto-saved in `models/` folder
4. **Train more**: Uncomment and run cell 10 to continue training

---

## 💡 Pro Tips

- Start with 100-200 episodes for quick testing
- Check `models/` folder for saved checkpoints
- Training graphs saved as `models/training_results.png`
- Press "Interrupt Kernel" (⏹️) to stop training early

---

## 📝 Customization

Want to change game difficulty?

In cell 3 (Game Environment), modify these values:
```python
self.pipe_velocity = 4      # Increase for faster pipes
self.pipe_gap_min = 120     # Decrease for smaller gaps
self.gravity = 1.0          # Increase for harder jumps
```

---

## 🆘 Need Help?

Check the full README.md for:
- Detailed technical information
- Advanced usage examples
- Troubleshooting guide
- Algorithm explanations

**Happy Training! 🚀**
