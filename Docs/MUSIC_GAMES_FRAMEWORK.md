# Music System & Games Framework

## Overview

This document outlines the music system and mini-games framework for the Eve VRChat world, including performance optimization, 18+ content handling, and multiplayer support.

---

## 1. Music System

### Architecture

```
MusicManager (Singleton)
├── AudioSources (Multiple for smooth transitions)
├── Playlist (Queue system)
├── UI Controls (In-world music player)
└── Network Sync (Multiplayer coordination)
```

### Features

#### Music Playback
- **Multiple Tracks** — Queue system for continuous playback
- **Smooth Transitions** — Cross-fade between songs
- **Volume Control** — Adjustable audio levels
- **Shuffle/Repeat** — Playlist modes
- **Time Display** — Current position and duration

#### Player Control
- **In-World UI** — Accessible music player interface
- **Controls:**
  - Play/Pause
  - Next/Previous track
  - Volume up/down
  - Shuffle toggle
  - Repeat mode (Off/One/All)

#### Audio Format Support
- **.ogg** — Recommended (compressed, VRChat optimized)
- **.wav** — Uncompressed (high quality)
- **.mp3** — Compatible (not recommended for VRChat)

### Implementation Details

#### AudioSource Configuration
```
- AudioSource 1: Currently playing track
- AudioSource 2: Next track (for smooth crossfade)
- CrossfadeDuration: 2 seconds
- Loop: False (managed by MusicManager)
```

#### Playlist Format
```json
{
  "tracks": [
    {
      "id": 1,
      "title": "Ambient Forest Dreams",
      "artist": "Eve Composer",
      "duration": 180,
      "path": "Assets/Audio/Music/Ambient_Forest.ogg",
      "category": "ambient"
    }
  ]
}
```

#### Network Synchronization
- **Sync Strategy:** Shared time-based playback (all players hear same position)
- **Method:** RPC calls for play/pause/next
- **Fallback:** Local playback if network fails

### Music Categories

1. **Ambient** — Peaceful background music
2. **Exploration** — Active exploration themes
3. **Relaxation** — Calm meditation music
4. **Celebration** — Upbeat party music
5. **Night** — Evening/night ambience
6. **Interactive** — Music for mini-games

### Storage Structure

```
Assets/Audio/Music/
├── Ambient/
│   ├── Ambient_Forest_Dreams.ogg
│   ├── Ambient_Magical_Night.ogg
│   └── Ambient_Fireplace_Crackling.ogg
├── Exploration/
│   ├── Exploration_Adventure.ogg
│   └── Exploration_Discovery.ogg
├── Relaxation/
│   ├── Relaxation_Meditation.ogg
│   └── Relaxation_Sleep.ogg
├── Party/
│   ├── Party_Upbeat_Dance.ogg
│   └── Party_Electronic_Vibes.ogg
├── Night/
│   ├── Night_Peaceful.ogg
│   └── Night_Mysterious.ogg
└── Games/
    ├── Game_Menu_Music.ogg
    ├── Game_Action_Music.ogg
    └── Game_Victory_Music.ogg
```

---

## 2. Mini-Games Framework

### Game Objectives

1. **Low Performance Overhead** — Lightweight games that don't impact FPS
2. **Accessibility** — Easy to understand, fun for all skill levels
3. **Social Interaction** — Encourage multiplayer participation
4. **Theme Fitting** — Match world aesthetic

### Game Selection

#### Game 1: Butterfly Catch
**Description:** Players catch butterflies by clicking or interacting with them

**Mechanics:**
- Butterflies appear throughout the world
- Click to catch (adds to score)
- Time limit: 2 minutes
- Multiplayer competitive or cooperative
- Scoring system:
  - Common butterfly: 10 points
  - Rare butterfly: 25 points
  - Shiny butterfly: 50 points

**Performance:**
- Uses existing butterfly prefabs
- Particle effects on catch
- Leaderboard (top 5 scores)
- Per-player tracking (no network overhead)

#### Game 2: Flower Match
**Description:** Memory matching game with flowers

**Mechanics:**
- 16 flower tiles (4x4 grid)
- Flip pairs to find matches
- Matches disappear
- Complete before time runs out
- 3 difficulty levels

**Performance:**
- Simple 2D UI overlay
- Minimal draw call increase
- Single-player focused
- Optional: 2-player vs mode

#### Game 3: Portal Puzzle
**Description:** Navigate portals to reach the goal

**Mechanics:**
- Timed puzzle challenge
- Navigate through portal sequence
- Reach the treasure chest
- Leaderboard for fastest times
- 3 difficulty levels

**Performance:**
- Uses existing portals
- Simple collision detection
- Lightweight timing system
- Excellent for LAN testing

#### Game 4: Firefly Collector
**Description:** Collect fireflies for aesthetic points

**Mechanics:**
- Harmless fireflies drift through forest
- Right-click to capture (animation)
- Build personal firefly collection
- Decorate firefly jar
- No time pressure (relaxing)

**Performance:**
- Very lightweight
- Perfect for social hanging out
- Optional particle effects
- No network coordination needed

#### Game 5: Music Guess
**Description:** Guess the song from short clips

**Mechanics:**
- Hear 3-5 second music clip
- Multiple choice answers
- 10 rounds per session
- Scoring and leaderboard
- Optional: Multiplayer vs mode

**Performance:**
- Uses existing audio system
- UI-based gameplay
- No visual processing
- Low network impact

### Game Architecture

```
GameManager (Singleton)
├── MinigameBase (Abstract base class)
│   ├── ButterflyGame
│   ├── FlowerMatch
│   ├── PortalPuzzle
│   ├── FireflyCollector
│   └── MusicGuess
├── ScoreSystem
│   ├── PlayerScores (Local)
│   ├── Leaderboard (Networked)
│   └── Achievements
├── UIManager
│   ├── GameMenu
│   ├── Scoreboard
│   ├── Timer
│   └── Results
└── AudioManager
    └── GameSoundEffects
```

### Game UI Design

**Location:** In-cabin on a magical board or mirror

**Interface:**
- Game selection menu (5 games available)
- Current leaderboard (top 5 scores)
- Quick stats (personal best, games played)
- Start game button
- Return to world button

### Leaderboard System

#### Storage
```
Leaderboard Entry:
{
  "playerName": "UserName",
  "score": 1250,
  "gameType": "butterfly_catch",
  "timestamp": "2026-06-10T12:30:00Z",
  "difficulty": "normal"
}
```

#### Persistence
- **Local:** Saved to PlayerPrefs (per device)
- **Networked:** Optional: Cloud sync (future enhancement)
- **Display:** Top 5 scores per game

#### Reset Strategy
- Weekly or monthly leaderboard reset
- Archive old records
- Seasonal competitions optional

### Performance Optimization

#### Draw Call Reduction
- Batch UI elements
- Use sprite atlases
- Reuse game assets
- LOD for game objects

#### Memory Management
- Unload unused game scenes
- Clear temporary objects after game
- Reuse prefabs
- Implement object pooling

#### Network Efficiency
- Minimize network calls
- Use RPC sparingly
- Buffer score updates
- Sync only essentials

### VRChat Compatibility

#### Hands & Controllers
- Mouse click support
- VR controller click detection
- Touch screen support
- Keyboard control (PC)

#### Multiplayer Handling
- Per-player score tracking
- No player collision in games
- Independent game sessions
- Optional spectator mode

#### Accessibility
- Text size adjustable
- Audio options (mute/volume)
- Colorblind modes
- Difficulty scaling

---

## 3. Performance Targets

### Frame Rate Guarantee
- **Target FPS:** 90+ at all times
- **Music System:** <1% CPU overhead
- **All Games:** <5% CPU overhead (combined)

### Optimization Techniques

#### Music System
```
- Single AudioSource per track (alternates between two)
- Compressed audio (OGG format)
- Streaming (not loading entire files)
- Fade-in/out (smooth transitions)
```

#### Game Performance
```
- Object pooling (reuse game objects)
- Draw call batching (combine meshes)
- LOD systems (reduce complexity at distance)
- CPU/GPU load balancing
```

#### Memory Usage
```
- Target: <500MB additional for games
- Music cache: <50MB
- UI: <100MB
- Game objects: <200MB
- Leaderboard: <50MB
```

### Profiling Checklist
- [ ] FPS stable at 90+
- [ ] No frame stutters during music changes
- [ ] Game load times < 2 seconds
- [ ] Memory stable over 30 minutes
- [ ] Network calls < 1KB/s
- [ ] CPU usage < 20% (single core)

---

## 4. Content Rating & Moderation

### 18+ Content Framework

#### Age Verification
- **Entry Dialog:** Ask age confirmation on first visit
- **Storage:** Remember per client (PlayerPrefs)
- **Reset:** Clear when leaving world

#### Age-Gated Areas

**Restricted Zone (18+):**
- Dance floor with adult-themed aesthetics
- Chill lounge with mature music
- Optional NSFW avatar filter settings

**Unrestricted Zone:**
- Main world and cabin (all ages)
- Family-friendly games
- General exploration areas

### Community Guidelines

#### Respectful Interaction Policy
```
All players must:
✓ Treat others with respect and kindness
✓ Honor personal boundaries
✓ Report inappropriate behavior
✓ Use respectful language
✓ Comply with VRChat ToS

Violations may result in:
- Muting/blocking other players
- World reporting to VRChat
- Removal from group sessions
```

#### Moderation Tools

**Available to Creators:**
- Player muting system
- Report functionality
- Area access control
- Instance reset option

**Available to Players:**
- Mute other players
- Report harassment
- Leave instance
- Block persistent offenders

### Content Filtering

#### Audio Filtering
- Option to filter certain music categories
- Content rating per track
- Warning system for explicit content

#### Avatar Restrictions (Optional)
- Age-appropriate avatar requirement (in 18+ zone)
- Explicit asset filtering
- Report system for violating avatars

---

## 5. Accessibility Features

### Audio Options
- **Music Volume:** Independent from SFX
- **Subtitle System:** Optional (for dialogue/music titles)
- **Audio Description:** Optional narratives
- **Mono Audio:** For hearing-impaired users

### Visual Options
- **UI Scaling:** Adjustable text size
- **Color Modes:** Normal, Deuteranopia, Protanopia, Tritanopia
- **High Contrast:** Optional high contrast UI
- **Text Display:** Music title/artist display

### Control Options
- **Alternative Controls:** Customizable keybinds
- **Auto-Play:** Optional automatic music progression
- **Haptic Feedback:** Optional (VR controllers)
- **Font Size:** Adjustable for readability

---

## 6. Future Enhancements

### Phase 2 (v0.4)
- [ ] Multiplayer cooperative games
- [ ] Seasonal events
- [ ] Achievement system
- [ ] Custom music upload (creator permission)

### Phase 3 (v0.5)
- [ ] Tournament system
- [ ] Friends leaderboards
- [ ] Social media sharing
- [ ] Advanced statistics

### Phase 4 (v1.x)
- [ ] Persistent world-wide leaderboards
- [ ] Cross-world leaderboards
- [ ] Advanced matchmaking
- [ ] Competitive leagues

---

## 7. Implementation Roadmap

### Week 1: Music System
- [ ] Create MusicManager script
- [ ] Implement audio source switching
- [ ] Build in-world UI
- [ ] Test crossfade functionality

### Week 2: Basic Games
- [ ] Implement Butterfly Catch
- [ ] Implement Flower Match
- [ ] Create game UI framework
- [ ] Test game mechanics

### Week 3: Advanced Features
- [ ] Leaderboard system
- [ ] Score persistence
- [ ] Optimization pass
- [ ] Performance profiling

### Week 4: Polish & Testing
- [ ] Integrate all systems
- [ ] Multiplayer testing
- [ ] Age verification system
- [ ] Final optimization

---

## 8. Script Template

### MusicManager Outline
```csharp
public class MusicManager : UdonSharpBehaviour
{
    private AudioSource[] _audioSources;
    private Queue<MusicTrack> _playlist;
    private int _currentTrackIndex = 0;
    
    public void PlayMusic(int trackIndex) { }
    public void PauseMusic() { }
    public void NextTrack() { }
    public void PreviousTrack() { }
    public void SetVolume(float volume) { }
    public void SetShuffle(bool enabled) { }
}

public class MinigameBase : UdonSharpBehaviour
{
    protected int _playerScore = 0;
    protected float _gameTime = 0f;
    
    public virtual void StartGame() { }
    public virtual void EndGame() { }
    public virtual void AddScore(int points) { }
    public virtual void Reset() { }
}
```

---

**Document Version:** 1.0  
**Last Updated:** 2026-06-10  
**Status:** Framework & Guidelines
