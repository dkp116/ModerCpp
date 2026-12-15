# Strategy 

Here you use composition to have the flexibiity to change the method you want to execute 

```cpp
class Navigation{
    private:
    IStrategy _strat;

    public:
    Natigation();
    void setStrategy(IStrategy strat){
        _strat = strat;
    }

    void execute(){
        _strat.execute();
    }
}

class IStrategy{
    public:
    virtual void execute(){
        
    }
}

class WalkingStartegy{
    void execute override{
        //something 
    }
}

class CyclingStrategy{
    void execute override{
        //something 
    }
}

```
