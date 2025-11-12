# Enhanced Flappy Bird with Deep Q-Learning (DQN)

A comprehensive Flappy Bird reinforcement learning project using **Double DQN** with major improvements over the original implementation. Fully compatible with Jupyter Notebook!

## 🚀 Major Features & Improvements

### 1. **Advanced DQN Architecture**
- ✅ **Double DQN**: Separate target network reduces Q-value overestimation
- ✅ **Dueling Network**: Splits state value and action advantage for better learning
- ✅ **Prioritized Experience Replay**: Learns from important experiences more frequently
- ✅ **Gradient Clipping**: Prevents training instability

### 2. **Enhanced Game Mechanics**
- 🎮 **Power-ups System**:
  - **Shield**: Protects from one collision
  - **Slow Motion**: Slows down time for easier navigation
  - **Score Boost**: Instant score increase
- 📈 **Dynamic Difficulty**: Game gets progressively harder as agent improves
- 🎯 **Variable Pipe Gaps**: Random gap sizes for more realistic gameplay
- 🎨 **Visual Effects**: Color-coded game states and power-ups

### 3. **Jupyter Notebook Integration**
- 📊 Real-time training visualization (scores, loss, epsilon)
- 🎬 Live game rendering during training
- 💾 Automatic checkpoint saving
- 📈 Comprehensive training statistics
- 🔄 Resume training from checkpoints

## 📋 Requirements

```
Python 3.7+
numpy
matplotlib
torch (PyTorch)
opencv-python
pillow
```

## 🔧 Installation

### Option 1: Install in Jupyter Notebook
Run the first cell in the notebook which contains:
```python
!pip install numpy matplotlib torch torchvision pillow opencv-python pygame ipython
```

### Option 2: Install via pip
```bash
pip install numpy matplotlib torch torchvision pillow opencv-python pygame ipython
```

### Option 3: Using conda
```bash
conda create -n flappybird python=3.8
conda activate flappybird
pip install numpy matplotlib torch torchvision pillow opencv-python pygame ipython
```

## 🎯 How to Run

### Quick Start
1. Open `FlappyBird_DQN.ipynb` in Jupyter Notebook/Lab
2. Run all cells sequentially
3. Training will start automatically with live visualization

### Training Parameters
```python
# In cell "7. Start Training"
trained_agent, history = train_agent(
    episodes=500,        # Number of training episodes
    render_every=25,     # Display progress every N episodes
    save_every=100       # Save checkpoint every N episodes
)
```

### Watch Trained Agent Play
```python
# In cell "9. Test the Trained Agent"
play_game(trained_agent, episodes=3, render_delay=0.03)
```

### Load Pre-trained Model
```python
agent = DoubleDQNAgent(state_size=8, action_size=2)
agent.load('models/dqn_flappy_final.pth')
play_game(agent, episodes=5)
```

## 📊 What to Expect

### Training Progress
- **Episodes 0-100**: Agent learns basic survival, random exploration
- **Episodes 100-300**: Starts passing pipes consistently
- **Episodes 300-500**: Scores improve significantly, learns power-up collection
- **Episodes 500+**: Master level play, adaptive to difficulty changes

### Performance Metrics
- **Average Score**: Typically reaches 10-20+ after 500 episodes
- **Max Score**: Can exceed 30-50 with extended training
- **Training Time**: ~10-30 minutes for 500 episodes (CPU)

## 🎮 Game Controls

### Actions
- **0**: Do nothing (bird falls)
- **1**: Jump (bird flaps)

### Power-ups
- 🛡️ **Gold Circle**: Shield (protects from collision)
- 💨 **Blue Circle**: Slow Motion (slows game speed)
- 💎 **Pink Circle**: Score Boost (+2 points)

### Visual Indicators
- **Red Bird**: Normal mode
- **Yellow Bird**: Slow motion active
- **Cyan Outline**: Shield active
- **Green Pipes**: Normal pipes
- **Dark Red Pipes**: Challenge pipes (higher difficulty)

## 📁 Project Structure

```
FlappyBirdRL_Modified/
│
├── FlappyBird_DQN.ipynb    # Main Jupyter notebook
├── README.md                # This file
│
└── models/                  # Auto-generated during training
    ├── dqn_flappy_100.pth
    ├── dqn_flappy_200.pth
    ├── dqn_flappy_final.pth
    ├── training_history.pkl
    └── training_results.png
```

## 🔬 Technical Details

### State Representation (8 features)
1. Bird Y position (normalized)
2. Bird velocity
3. Horizontal distance to next pipe
4. Gap top position
5. Gap bottom position
6. Gap size
7. Shield active (0/1)
8. Slow motion active (0/1)

### Neural Network Architecture
```
Input (8) → Dense(256) → ReLU → Dropout(0.2) → Dense(128) → ReLU → Dropout(0.2)
           ↓
    Value Stream (1)    Advantage Stream (2)
           ↓                     ↓
         Q-values = V(s) + (A(s,a) - mean(A(s)))
```

### Hyperparameters
- **Learning Rate**: 0.0001
- **Discount Factor (γ)**: 0.99
- **Epsilon Decay**: 0.995
- **Batch Size**: 64
- **Memory Capacity**: 100,000
- **Target Network Update**: Every 1000 steps

## 🎓 Differences from Original

### Original DeepLearningFlappyBird
- Basic DQN with single network
- Simple experience replay
- Static game difficulty
- No power-ups
- PyGame rendering (not Jupyter-friendly)
- Convolutional network for image processing

### This Enhanced Version
- **Double DQN** with dueling architecture
- **Prioritized experience replay**
- **Dynamic difficulty** progression
- **Power-ups system** (3 types)
- **Jupyter-optimized** rendering with matplotlib
- **Fully vector-based** state representation (faster)
- Real-time training visualization
- Modular, well-documented code

## 🐛 Troubleshooting

### Issue: "CUDA out of memory"
**Solution**: The code automatically uses CPU if GPU is unavailable. To force CPU:
```python
device = torch.device("cpu")
```

### Issue: Training is too slow
**Solution**: 
- Reduce `episodes` to 200-300 for quick testing
- Increase `render_every` to 100 (less visualization overhead)
- Use GPU if available

### Issue: Agent not learning
**Solution**:
- Ensure epsilon is decaying properly (check graphs)
- Try training for more episodes (1000+)
- Reduce learning rate to 0.00001
- Check memory is filling up (`len(agent.memory)`)

### Issue: Plots not showing
**Solution**:
```python
%matplotlib inline  # Add at top of notebook
```

## 📈 Tips for Better Training

1. **Start Small**: Test with 100-200 episodes first
2. **Monitor Graphs**: Loss should decrease, scores should increase
3. **Save Often**: Checkpoints saved every 100 episodes
4. **Adjust Epsilon**: Lower starting epsilon if agent is too random
5. **Tune Rewards**: Modify reward values in `FlappyBirdEnhanced.step()`

## 🎯 Advanced Usage

### Custom Reward Function
```python
# In FlappyBirdEnhanced.step() method
reward = 0.1  # Alive reward
# Modify these values to change learning behavior
```

### Change Difficulty
```python
env = FlappyBirdEnhanced()
env.pipe_velocity = 6  # Faster pipes
env.pipe_gap_min = 100  # Smaller gaps
```

### Visualize Q-values
```python
with torch.no_grad():
    state_tensor = torch.FloatTensor(state).unsqueeze(0)
    q_values = agent.policy_net(state_tensor)
    print(f"Q(do nothing): {q_values[0][0]:.3f}")
    print(f"Q(jump): {q_values[0][1]:.3f}")
```

## 📚 References

1. [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) - Original DQN paper
2. [Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461)
3. [Dueling Network Architectures](https://arxiv.org/abs/1511.06581)
4. [Prioritized Experience Replay](https://arxiv.org/abs/1511.05952)
5. [Original Flappy Bird DQN](https://github.com/yenchenlin/DeepLearningFlappyBird)

## 📝 License

MIT License - Feel free to use and modify!

## 🙏 Credits

- Original game concept: Dong Nguyen (Flappy Bird)
- Original DQN implementation: [yenchenlin](https://github.com/yenchenlin/DeepLearningFlappyBird)
- Enhanced version with major improvements: This project

## 🤝 Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements!

## 📞 Support

If you encounter any issues:
1. Check the Troubleshooting section
2. Review hyperparameters
3. Try with default settings first
4. Check Python/library versions

---

**Happy Training! 🎮🤖**
