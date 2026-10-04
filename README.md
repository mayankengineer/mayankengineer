#include <stdio.h>
#include <string.h>
#include <stdlib.h>

#define MAX_ITEMS 100


int item_id[MAX_ITEMS];
char item_name[MAX_ITEMS][50]; 
int item_quantity[MAX_ITEMS];
int item_count = 0; 


void addItem();
void displayInventory();
void searchItem();
void updateQuantity();

int main() {
    int choice;

    while(1) {
        // Main Menu
        printf("\n=== INVENTORY MANAGEMENT SYSTEM ===");
        printf("\n1. Add New Item");
        printf("\n2. Display All Items");
        printf("\n3. Search Item by ID");
        printf("\n4. Update Item Quantity");
        printf("\n5. Exit");
        printf("\nEnter your choice (1-5): ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                addItem();
                break;
            case 2:
                displayInventory();
                break;
            case 3:
                searchItem();
                break;
            case 4:
                updateQuantity();
                break;
            case 5:
                printf("\nThank you for using Inventory Management System!\n");
                exit(0);
            default:
                printf("\nInvalid choice! Please try again.\n");
        }
    }
    return 0;
void addItem() {
    if (item_count >= MAX_ITEMS) {
        printf("\nInventory Full! Aur items add nahi kiye jaa sakte.\n");
        return;
    }

    int temp_id, i, exists = 0;

    printf("\nEnter Item ID: ");
    scanf("%d", &temp_id);

    
    for(i = 0; i < item_count; i++) {
        if(item_id[i] == temp_id) {
            exists = 1;
            break;
        }
    }

    if(exists == 1) {
        printf("\nError: Yeh ID pehle se maujood hai! Nayi ID use karein.\n");
        return;
    }

    
    item_id[item_count] = temp_id;

    printf("Enter Item Name (Bina space ke): ");
    scanf("%s", item_name[item_count]);

    printf("Enter Quantity: ");
    scanf("%d", &item_quantity[item_count]);

    item_count++; 
    printf("\nItem successfully add ho gaya!\n");
}

// 2. Saare Items Dekhne Ka Function
void displayInventory() {
    if (item_count == 0) {
        printf("\nInventory khali hai! Pehle items add karein.\n");
        return;
    }

    printf("\n--------------------------------------------");
    printf("\n%-10s %-20s %-10s", "Item ID", "Item Name", "Quantity");
    printf("\n--------------------------------------------");

    for(int i = 0; i < item_count; i++) {
        printf("\n%-10d %-20s %-10d", item_id[i], item_name[i], item_quantity[i]);
    }
    printf("\n--------------------------------------------\n");
}


void searchItem() {
    if (item_count == 0) {
        printf("\nInventory khali hai!\n");
        return;
    }

    int s_id, found = 0;
    printf("\nSearch karne ke liye Item ID dalein: ");
    scanf("%d", &s_id);

    for(int i = 0; i < item_count; i++) {
        if(item_id[i] == s_id) {
            printf("\nItem Mil Gaya!");
            printf("\nID: %d", item_id[i]);
            printf("\nName: %s", item_name[i]);
            printf("\nQuantity: %d\n", item_quantity[i]);
            found = 1;
            break;
        }
    }

    if(!found) {
        printf("\nItem ID %d nahi mili.\n", s_id);
    }
}


void updateQuantity() {
    if (item_count == 0) {
        printf("\nInventory khali hai!\n");
        return;
    }

    int u_id, found = 0;
    printf("\nQuantity update karne ke liye Item ID dalein: ");
    scanf("%d", &u_id);

    for(int i = 0; i < item_count; i++) {
        if(item_id[i] == u_id) {
            printf("\nCurrent Quantity of %s is: %d", item_name[i], item_quantity[i]);
            printf("\nNayi Quantity dalein: ");
            scanf("%d", &item_quantity[i]);
            printf("\nQuantity successfully update ho gayi!\n");
            found = 1;
            break;
        }
    }

    if(!found) {
        printf("\nItem ID %d nahi mili.\n", u_id);
    }
    printf("Thankou for coming mayank software");
}
