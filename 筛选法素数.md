#include <iostream>
#include<cmath>
#include<string>
#include<sstream>
#include<iomanip>
using namespace std;
int main(int argc, const char * argv[]) {
    int max=100001;
    int prime[max];
    int i;
    for( i=0;i<max;++i){
        prime[i]=0;
    }
   // prime[1]=0;
    cout<<(int)sqrt(max)<<endl;
    for(int i=2;i<(int)sqrt(max);++i )
    {
        for(int j=2;j*i<max;j++){
            prime[i*j]=1;
        }
    }
    for(int i=2;i<max;++i)
        if(prime[i]==0)
            cout<<i<<" ";
     

  

   
 
}
