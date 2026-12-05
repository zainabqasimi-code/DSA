#include <stdio.h>
#include <stdlib.h>

int MIN(int arr[], int k, int n)
{
    int min = arr[k];
    int loc = k;

    for(int j = k+1; j < n; j++)
    {
        if(min > arr[j])
        {
            min = arr[j];
            loc = j;
        }
    }
    return loc;
}

void selection(int arr[], int n)
{
    int loc, temp;

    for(int k = 0; k < n-1; k++)
    {
        loc = MIN(arr, k, n);

        temp = arr[k];
        arr[k] = arr[loc];
        arr[loc] = temp;
    }
}

int main()
{
    int n = 8;
    int* arr = malloc(n * sizeof(int));

    if(arr == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    arr[0] = 37;
    arr[1] = 16;
    arr[2] = 114;
    arr[3] = 118;
    arr[4] = 23;
    arr[5] = 48;
    arr[6] = 91;
    arr[7] = 30;

    selection(arr, n);

    printf("Sorted array: \n");

    for(int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }

    printf("\n");

    int* temp = realloc(arr, (n+1)*sizeof(int));

    if(temp == NULL)
    {
        printf("Memory allocation failed\n");
        free(arr);
        return 1;
    }

    arr = temp;

    int num = 68;
    int i = n-1;

    while(i >= 0 && arr[i] > num)
    {
        arr[i+1] = arr[i];
        i--;
    }

    arr[i+1] = num;
    n++;

    printf("After insertion: \n");

    for(int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }

    printf("\n");

    free(arr);

    return 0;
}
