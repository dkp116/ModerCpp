# State 

# When to use 
We want to use this design pattern, when we want to dynamically change an objects behaviour depedning on some sort off state that the object is in, each with their own implmentaiton 

# Difference with strategy pattern 
The states may be aware of each other 

```cpp

#include <iostream>
#include <memory>
using namespace std;

// Forward declaration
class Player;

// State interface
class State {
public:
    virtual void pressPlay(Player& player) = 0;
    virtual void pressLock(Player& player) = 0;
    virtual ~State() = default;
};

// Context
class Player {
private:
    unique_ptr<State> _playerState;

public:
    Player(unique_ptr<State> state)
        : _playerState(move(state)) {}

    void changeState(unique_ptr<State> newState) {
        _playerState = move(newState);
    }

    void pressPlay() {
        _playerState->pressPlay(*this);
    }

    void pressLock() {
        _playerState->pressLock(*this);
    }
};

// Concrete states
class LockState : public State {
public:
    void pressPlay(Player& player) override {
        cout << "Unlock player first!" << endl;
    }

    void pressLock(Player& player) override {
        cout << "Player is already locked!" << endl;
    }
};

class ReadyState : public State {
public:
    void pressPlay(Player& player) override {
        cout << "Playing music!" << endl;
        player.changeState(make_unique<PlayState>());
    }

    void pressLock(Player& player) override {
        cout << "Locking player!" << endl;
        player.changeState(make_unique<LockState>());
    }
};

class PlayState : public State {
public:
    void pressPlay(Player& player) override {
        cout << "Already playing!" << endl;
    }

    void pressLock(Player& player) override {
        cout << "Stopping and locking player!" << endl;
        player.changeState(make_unique<LockState>());
    }
};

```