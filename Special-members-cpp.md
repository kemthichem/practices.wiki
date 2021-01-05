=== implicitly defined in class====
1. default constructor
    A(){}
    A a;
2. destructor
    ~A(){}
    exit scope
3. copy constructor : 
    A(const A& a){}
    A a1 = a;
4. copy assignment:
    A& operator=(const A& a){ return *this;}    
    a1 = a;
5. move constructor:
    A(const A& a){std::move}   
    A a1 = func();
6. move assignment:
    A& operator=(const A&& a){ std::move; return *this;}
    a1 = func();

