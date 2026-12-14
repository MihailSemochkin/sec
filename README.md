#include <stdio.h>

int main(){
    int arr[100];  
    int n;        
    int count = 0; 
   
    printf("Введите количество элементов: ");
    scanf("%d", &n);

    
    printf("Введите элементы массива:\n");
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    
    for (int i = 0; i < n - 1; i++) {
        
        if (arr[i] == 0 || arr[i + 1] == 0) {
            continue;
        }

       
        if ((arr[i] > 0 && arr[i + 1] < 0) || (arr[i] < 0 && arr[i + 1] > 0)) {
            count++;
        }
    }

    
    printf("Количество пар с разными знаками: %d\n", count);

    return 0;
}
