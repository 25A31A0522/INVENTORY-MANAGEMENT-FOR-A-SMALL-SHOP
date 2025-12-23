# INVENTORY-MANAGEMENT-FOR-A-SMALL-SHOP
C program project 
#include <stdio.h>
#include <string.h>

struct Product {
    int id;
    char name[50];
    float price;
    int quantity;
};

int main() {
    struct Product p[100];
    int choice, count = 0, i, searchId;
    float totalValue;

    do {
        printf("\n===== INVENTORY MANAGEMENT SYSTEM =====\n");
        printf("1. Add Product\n");
        printf("2. Display Products\n");
        printf("3. Search Product\n");
        printf("4. Sell Product\n");
        printf("5. Restock Product\n");
        printf("6. Total Inventory Value
