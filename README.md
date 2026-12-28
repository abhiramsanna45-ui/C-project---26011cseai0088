#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/stat.h>

#define BUF_SIZE  1024
#define NAME_SIZE 260
#define MAX_FILES 20


static FILE *open_file(const char *name, const char *mode)
{
    FILE *fp = fopen(name, mode);
    if (fp == NULL)
        perror(name);
    return fp;
}

static int same_file(const char *a, const char *b)
{
    struct stat sa, sb;

    if (strcmp(a, b) == 0)
        return 1;
    if (stat(a, &sa) != 0 || stat(b, &sb) != 0)
        return 0;

    return sa.st_ino != 0 && sa.st_ino == sb.st_ino && sa.st_dev == sb.st_dev;
}


static int check_input(const char *in, const char *out)
{
    FILE *fp;

    if (same_file(in, out)) {
        fprintf(stderr, "Error: input and output are the same file (%s).\n", in);
        return 0;
    }
    fp = open_file(in, "r");
    if (fp == NULL)
        return 0;
    fclose(fp);
    return 1;
}

static int stream_lines(FILE *in, FILE *out, int number, char *last)
{
    char buf[BUF_SIZE];
    unsigned long line = 1;
    int at_start = 1;

    *last = '\n';
    while (fgets(buf, sizeof buf, in) != NULL) {
        size_t len = strlen(buf);

        if (number && at_start && fprintf(out, "%lu: ", line++) < 0)
            break;
        if (fputs(buf, out) == EOF)
            break;
        if (len > 0)
            *last = buf[len - 1];
        at_start = (*last == '\n');
    }

    if (ferror(in)) {
        fprintf(stderr, "Error: failed while reading.\n");
        return 0;
    }
    if (ferror(out)) {
        fprintf(stderr, "Error: failed while writing.\n");
        return 0;
    }
    return 1;
}
static int process(char names[][NAME_SIZE], int count,
                   const char *dest, int number)
{
    FILE *in, *out;
    char last = '\n';
    int i, ok = 1;


    for (i = 0; i < count; i++)
        if (!check_input(names[i], dest))
            return 0;

    out = open_file(dest, "w");
    if (out == NULL)
        return 0;

    for (i = 0; i < count && ok; i++) {

        if (last != '\n' && fputc('\n', out) == EOF) {
            perror(dest);
            ok = 0;
            break;
        }
        in = open_file(names[i], "r");
        if (in == NULL) {
            ok = 0;
            break;
        }
        ok = stream_lines(in, out, number, &last);
        if (fclose(in) == EOF) {
            perror(names[i]);
            ok = 0;
        }
    }


    if (fclose(out) == EOF) {
        perror(dest);
        ok = 0;
    }
    if (!ok)
        fprintf(stderr, "Warning: %s may be incomplete.\n", dest);
    return ok;
}


static int view_file(const char *name)
{
    FILE *in = open_file(name, "r");
    char last;
    int ok;

    if (in == NULL)
        return 0;
    ok = stream_lines(in, stdout, 1, &last);
    if (last != '\n')
        putchar('\n');
    if (fclose(in) == EOF) {
        perror(name);
        ok = 0;
    }
    return ok;
}


static int prompt(const char *msg, char *buf, size_t size)
{
    size_t len;
    int c;

    for (;;) {
        printf("%s", msg);
        fflush(stdout);
        if (fgets(buf, (int)size, stdin) == NULL)
            return 0;
        len = strcspn(buf, "\n");
        if (buf[len] != '\n' && !feof(stdin)) {
            while ((c = getchar()) != '\n' && c != EOF)
                ;
            printf("Input too long, try again.\n");
            continue;
        }
        buf[len] = '\0';
        if (len > 0)
            return 1;
        printf("Input cannot be empty.\n");
    }
}

int main(void)
{
    static char names[MAX_FILES][NAME_SIZE];
    char dest[NAME_SIZE], choice[16], num[16];
    char *end;
    long count;
    int i;

    for (;;) {
        printf("\n===== File Utility =====\n"
               "1. Copy a file\n"
               "2. Merge files\n"
               "3. Create line-numbered copy\n"
               "4. View file with line numbers\n"
               "5. Exit\n");
        if (!prompt("Enter choice: ", choice, sizeof choice))
            break;

        if (strcmp(choice, "1") == 0 || strcmp(choice, "3") == 0) {
            int number = (choice[0] == '3');

            if (!prompt("Source file: ", names[0], NAME_SIZE) ||
                !prompt("Destination file: ", dest, NAME_SIZE))
                break;
            if (process(names, 1, dest, number))
                printf("Success: %s created.\n", dest);
        } else if (strcmp(choice, "2") == 0) {
            if (!prompt("How many files to merge (2-20): ", num, sizeof num))
                break;
            count = strtol(num, &end, 10);
            if (*end != '\0' || count < 2 || count > MAX_FILES) {
                printf("Invalid number of files.\n");
                continue;
            }
            for (i = 0; i < count; i++) {
                printf("File %d\n", i + 1);
                if (!prompt("Name: ", names[i], NAME_SIZE))
                    return EXIT_SUCCESS;
            }
            if (!prompt("Destination file: ", dest, NAME_SIZE))
                break;
            if (process(names, (int)count, dest, 0))
                printf("Success: %ld files merged into %s.\n", count, dest);
        } else if (strcmp(choice, "4") == 0) {
            if (!prompt("File to view: ", names[0], NAME_SIZE))
                break;
            view_file(names[0]);
        } else if (strcmp(choice, "5") == 0) {
            break;
        } else {
            printf("Invalid choice.\n");
        }
    }
    return EXIT_SUCCESS;
}
