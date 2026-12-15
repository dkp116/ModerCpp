# Template 

This method is used when you have multi step behaviour that is similar across many classes, for example with a document miner, you can have different type sof documents like pdf, docx, txt files and we will have the steps of opening file; extract text ; save text somewhere, but that implementation of these steps would be differnet depending on what is sent across.

example 
```cpp
class ExtractionTemplate{
    public:
    ExtractionTemplate();
    virtual void openFile() =0;
    virtual void closeFile() =0;
    virtual void parseFile() = 0 ;

}


class DocumentExtraction : public ExtractionTemplate{
    public:
    ExtractionTemplate();
     void openFile() overrride {
        //
    }
     void closeFile() overrride{

    };
     void parseFile() {

    } ;

}
```

You use this when you want to keep the algorithm fixed and would use the Strategy pattern when you want the flexible to be completely different.
