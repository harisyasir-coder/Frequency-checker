# Frequency-checker
this is C++ program to know the frequency of a digit in a number

#include <iostream>
using namespace std;
int frequency(int number, int digit) {
    int a{};
    if (number == 0 && digit == 0) 
        return 1;
    while (number > 0) {
        if (number % 10 == digit)
            a++;
        number = number / 10;
    }
    return a;
}
int main() {
    int a,b,c;
    cout<<"enter a number ";
    cin>>a;
    cout<<"enter the digit to check frequency ";
    cin>>b;
    c=frequency(a,b);
    cout<<"frequency of "<<b<<" in number "<<a<<" is "<<c;
}
