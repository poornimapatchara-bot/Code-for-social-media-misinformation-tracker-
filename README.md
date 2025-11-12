C Project: Social Media Misinformation Tracker

#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <stdlib.h>

// Function declarations
void analyzePost(char post[]);
void analyzeFile();
void toLowerCase(char *str);

// Global fake keywords list
char *fake_words[] = {
    "fake", "miracle", "shocking", "unbelievable", "click",
    "free", "money", "rumor", "viral", "hoax", "exclusive",
    "breaking", "win", "urgent", "giveaway", "limited", "leaked",
    "cure", "magic", "secret", "truth", "alert", "guaranteed", "claim",
    "offer", "jackpot", "prize", "deal", "amazing", "mustsee",
    "controversial", "incredible", "discount", "unreal", "sensational",
    "proof", "hidden", "insider", "reveal", "explosive", "forbidden",
    "banned", "share", "trending"
};

int total_words = sizeof(fake_words) / sizeof(fake_words[0]);

// Main program starts
int main() {
    int choice;

    printf("=============================================================\n");
    printf(" SOCIAL MEDIA  MISINFORMATION TRACKER (Advanced C Project)\n");
    printf("=============================================================\n");
    printf("Developed by Team: Digital Truth Finders\n");
    printf("-------------------------------------------------------------\n");

    while (1) {
        printf("\nMAIN MENU\n");
        printf(" Analyze a single social media post\n");
        printf(" Analyze multiple posts from file\n");
        printf("  Read awareness tips\n");
        printf("  About the project\n");
        printf("  Exit\n");
        printf("-------------------------------------------------------------\n");
        printf("Enter your choice (1-5): ");
        scanf("%d", &choice);
        getchar();  // clear input buffer

        switch (choice) {
            case 1: {
                char post[1000];
                printf("\nEnter the social media post:\n");
                fgets(post, sizeof(post), stdin);
                analyzePost(post);
                break;
            }
            case 2:
                analyzeFile();
                break;
            case 3:
                printf("\n AWARENESS TIPS TO AVOID MISINFORMATION:\n");
                printf("-------------------------------------------------------------\n");
                printf("  Always verify the source before sharing any post.\n");
                printf("  Avoid sensational headlines and emotional triggers.\n");
                printf(" Check the date and context of news.\n");
                printf("  Use fact-checking websites like BoomLive or AltNews.\n");
                printf("  Report fake posts to the platform.\n");
                printf("-------------------------------------------------------------\n");
                break;
            case 4:
                printf("\n ABOUT THE PROJECT:\n");
                printf("-------------------------------------------------------------\n");
                printf("This project detects possible misinformation in social media posts.\n");
                printf("It uses a keyword-based text analysis method written fully in C.\n");
                printf("Features include:\n");
                printf(" Single or batch analysis of posts\n");
                printf(" Fake keyword detection\n");
                printf(" Misinformation scoring and reporting\n");
                printf(" Awareness messages for digital safety\n");
                printf("-------------------------------------------------------------\n");
                printf(" TEAM MEMBERS:\n");
                printf("Niharika Ramanaboina\n");
                printf(" poornima patchara\n");
                printf(" yogamrutha panchada\n");
                printf("-------------------------------------------------------------\n");
                break;
            case 5:
                printf("\n Thank you for using the Misinformation Tracker!\n");
                printf("Stay informed, stay safe online. \n");
                printf("=============================================================\n");
                exit(0);
            default:
                printf(" Invalid choice. Please select from 1-5.\n");
        }
    }
    return 0;
}

// -------------------------------------------------------------
// Function to convert a string to lowercase
void toLowerCase(char *str) {
    for (int i = 0; str[i]; i++) {
        str[i] = tolower(str[i]);
    }
}

// -------------------------------------------------------------
// Function to analyze a single post
void analyzePost(char post[]) {
    int count = 0;
    toLowerCase(post);

    printf("\nAnalyzing post for suspicious keywords...\n");
    printf("-------------------------------------------------------------\n");

    for (int i = 0; i < total_words; i++) {
        if (strstr(post, fake_words[i]) != NULL) {
            printf("   Found suspicious word: '%s'\n", fake_words[i]);
            count++;
        }
    }

    printf("-------------------------------------------------------------\n");
    printf(" Misinformation Keyword Count: %d out of %d\n", count, total_words);

    // Calculate percentage
    float score = ((float)count / total_words) * 100;
    printf(" Misinformation Score: %.2f%%\n", score);
    printf("-------------------------------------------------------------\n");

    if (count == 0)
        printf(" This post seems reliable. No fake indicators found.\n");
    else if (count <= 3)
        printf(" Possibly misleading. Verify before sharing.\n");
    else if (count <= 6)
        printf("High risk! Contains multiple  fake indicators.\n");
    else
        printf(" Extremely suspicious post! Avoid sharing.\n");

    printf("-------------------------------------------------------------\n");
}

// -------------------------------------------------------------
// Function to analyze multiple posts from file
void analyzeFile() {
    FILE *fp;
    char line[1000];
    int total_posts = 0, suspicious_posts = 0;

    fp = fopen("posts.txt", "r");
    if (fp == NULL) {
        printf(" Error: Could not open file 'posts.txt'. Make sure it exists.\n");
        return;
    }

    printf("\n Reading posts from 'posts.txt'...\n");
    printf("-------------------------------------------------------------\n");

    while (fgets(line, sizeof(line), fp)) {
        total_posts++;
        int count = 0;
        toLowerCase(line);
        for (int i = 0; i < total_words; i++) {
            if (strstr(line, fake_words[i]) != NULL) {
                count++;
            }
        }
        if (count >= 3) {
            suspicious_posts++;
            printf("Post %d:   Possible misinformation detected.\n", total_posts);
        } else {
            printf("Post %d:  Seems reliable.\n", total_posts);
        }
    }

    fclose(fp);

    printf("-------------------------------------------------------------\n");
    printf(" FILE REPORT SUMMARY:\n");
    printf(" Total posts analyzed: %d\n", total_posts);
    printf(" Posts flagged as suspicious: %d\n", suspicious_posts);
    float percent = (total_posts > 0) ? ((float)suspicious_posts / total_posts) * 100 : 0;
    printf(" Overall Misinformation Rate: %.2f%%\n", percent);
    printf("-------------------------------------------------------------\n");
    printf(" Analysis complete. Results based on keyword matching logic.\n");
    printf("=============================================================\n");
}


---

 Sample posts.txt File

Breaking news! Win a free iPhone today!
Government releases new education policy for students.
Unbelievable cure for weight loss! Click now!
Exclusive leaked deal on viral products!
Scientists reveal magic truth about energy drink.


---

 Example Output

 Reading posts from 'posts.txt'...

Post 1:   Possible misinformation detected.
Post 2:  Seems reliable.
Post 3:   Possible misinformation detected.
Post 4:   Possible misinformation detected.
Post 5:   Possible misinformation detected.# Code-for-social-media-misinformation-tracker-
