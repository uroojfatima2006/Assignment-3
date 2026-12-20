#include <iostream>
#include <string>
#include <ctime>
using namespace std;

// ---------------- Personalized parameters ----------------
const int RR = 55;
const int T_DIGIT = RR / 10;                    // 5
const int U_DIGIT = RR % 10;                    // 5
const int N = 8 + (RR % 5);                     // 8 records
const int VIP_ID = RR * 100 + 99;               // 5599
const int SEARCH_ID = RR * 100 + ((RR % 10) + 1); // 5506
const int MISSING_ID = RR * 100;                // 5500

// ---------------- Banner ----------------
void printBanner() {
    time_t now = time(0);
    tm *lt = localtime(&now);
    char dateBuf[20], timeBuf[20];
    strftime(dateBuf, sizeof(dateBuf), "%d-%m-%Y", lt);
    strftime(timeBuf, sizeof(timeBuf), "%H:%M:%S", lt);
    cout << "\n=========================================================\n";
    cout << "DATA STRUCTURES AND ALGORITHMS\n";
    cout << "ASSIGNMENT 3\n";
    cout << "Student Name : Urooj Fatima\n";
    cout << "Roll Number  : F24-0655\n";
    cout << "Date         : " << dateBuf << "\n";
    cout << "Time         : " << timeBuf << "\n";
    cout << "=========================================================\n";
}

// ---------------- Record ----------------
struct Record {
    int id;
    string name;
    string item;
    int priority;
};

int priorityOf(int k) {
    return ((k * (U_DIGIT + 2) + T_DIGIT) % 3) + 1;
}

const string NAMES[8] = {"Urooj Fatima", "Hira Aslam", "Zara Iqbal", "Ahmed Raza",
                         "Maryam Siddiqui", "Hassan Butt", "Noor Fatima", "Saad Mehmood"};
const string ITEMS[8] = {"Paracetamol 500mg", "Cetirizine 10mg", "Omeprazole 20mg", "Ibuprofen 400mg",
                         "Amoxicillin 500mg", "ORS Sachet", "Metformin 500mg", "Vitamin D3 Syrup"};

Record makeRecord(int k) { // k = 1..N
    Record r;
    r.id = RR * 100 + k;
    r.name = NAMES[k - 1];
    r.item = ITEMS[k - 1];
    r.priority = priorityOf(k);
    return r;
}

Record makeVIP() {
    Record r;
    r.id = VIP_ID;
    r.name = "Dr. Imran Qureshi (VIP)";
    r.item = "Emergency Injection";
    r.priority = 1;
    return r;
}

void printRecord(const Record &r) {
    cout << "[ID: " << r.id << " | " << r.name << " | " << r.item
         << " | Priority: " << r.priority << "]";
}

// =========================================================
// PART 1: Queue using singly linked list (FIFO)
// =========================================================
struct QNode {
    Record data;
    QNode *next;
};

class LinkedQueue {
    QNode *frontPtr, *rearPtr;
    int count;
public:
    LinkedQueue() : frontPtr(NULL), rearPtr(NULL), count(0) {}
    ~LinkedQueue() { while (!isEmpty()) { Record r; dequeue(r, false); } }

    bool isEmpty() const { return frontPtr == NULL; }
    int size() const { return count; }

    void enqueue(const Record &r) {
        QNode *n = new QNode;
        n->data = r;
        n->next = NULL;
        if (isEmpty()) frontPtr = rearPtr = n;
        else { rearPtr->next = n; rearPtr = n; }
        count++;
        cout << "Enqueued: "; printRecord(r); cout << "\n";
    }

    bool dequeue(Record &out, bool verbose = true) {
        if (isEmpty()) {
            if (verbose) cout << "UNDERFLOW: Cannot dequeue, the queue is empty.\n";
            return false;
        }
        QNode *t = frontPtr;
        out = t->data;
        frontPtr = frontPtr->next;
        if (frontPtr == NULL) rearPtr = NULL;
        delete t;
        count--;
        return true;
    }

    void front() const {
        if (isEmpty()) cout << "Front: queue is empty\n";
        else { cout << "Front: "; printRecord(frontPtr->data); cout << "\n"; }
    }

    void rear() const {
        if (isEmpty()) cout << "Rear : queue is empty\n";
        else { cout << "Rear : "; printRecord(rearPtr->data); cout << "\n"; }
    }

    void display() const {
        if (isEmpty()) { cout << "Queue is empty.\n"; return; }
        cout << "FRONT -> ";
        for (QNode *p = frontPtr; p != NULL; p = p->next) {
            cout << p->data.id << (p->next ? " -> " : "");
        }
        cout << " <- REAR\n";
        for (QNode *p = frontPtr; p != NULL; p = p->next) {
            cout << "  "; printRecord(p->data); cout << "\n";
        }
        cout << "Size: " << count << "\n";
    }
};

void part1() {
    cout << "\n===== PART 1: QUEUE (Singly Linked List, FIFO) =====\n";
    LinkedQueue q;
    cout << "\n--- Enqueue all " << N << " records ---\n";
    for (int k = 1; k <= N; k++) q.enqueue(makeRecord(k));
    cout << "\n--- Complete queue ---\n";
    q.display();

    Record r;
    for (int i = 1; i <= 3; i++) {
        cout << "\n--- Dequeue #" << i << " ---\n";
        q.dequeue(r);
        cout << "Served: "; printRecord(r); cout << "\n";
        q.front();
        q.rear();
        cout << "Current queue size: " << q.size() << "\n";
    }

    cout << "\n--- Emptying the queue ---\n";
    while (q.dequeue(r, false)) { cout << "Served: "; printRecord(r); cout << "\n"; }
    cout << "Is queue empty? " << (q.isEmpty() ? "Yes" : "No") << "\n";

    cout << "\n--- Dequeue attempted on EMPTY queue ---\n";
    q.dequeue(r);
    q.front();
    q.display();
}

// =========================================================
// PART 2: Priority queue using sorted singly linked list
// (lower priority number = served first; equal priority = FIFO)
// =========================================================
struct PNode {
    Record data;
    PNode *next;
};

class PriorityQueueLL {
    PNode *head;
public:
    PriorityQueueLL() : head(NULL) {}
    ~PriorityQueueLL() { while (head) { PNode *t = head; head = head->next; delete t; } }

    bool isEmpty() const { return head == NULL; }

    void insert(const Record &r) {
        PNode *n = new PNode;
        n->data = r;
        n->next = NULL;
        // new node goes before the first node with a strictly greater priority number
        if (head == NULL || head->data.priority > r.priority) {
            n->next = head;
            head = n;
        } else {
            PNode *p = head;
            while (p->next != NULL && p->next->data.priority <= r.priority) p = p->next;
            n->next = p->next;
            p->next = n;
        }
        cout << "Inserted: "; printRecord(r); cout << "\n";
        display();
        cout << "\n";
    }

    bool serve(Record &out) {
        if (isEmpty()) return false;
        PNode *t = head;
        out = t->data;
        head = head->next;
        delete t;
        return true;
    }

    void display() const {
        cout << "HEAD -> ";
        for (PNode *p = head; p != NULL; p = p->next)
            cout << "[" << p->data.id << " | P" << p->data.priority << "] -> ";
        cout << "NULL\n";
    }
};

void part2() {
    cout << "\n===== PART 2: PRIORITY QUEUE (Sorted Linked List) =====\n\n";
    PriorityQueueLL pq;
    for (int k = 1; k <= N; k++) pq.insert(makeRecord(k));

    cout << "--- Serving all records one at a time ---\n";
    Record r;
    int c = 1;
    while (pq.serve(r)) {
        cout << "Serving #" << c++ << ": "; printRecord(r); cout << "\n";
    }
    cout << "\nAll records served. Is priority queue empty? " << (pq.isEmpty() ? "Yes" : "No") << "\n";
    cout << "NOTE: Priorities are 1, 2 and 3 for RR = " << RR
         << ". Lower number is served first, and equal priorities are served in arrival order (FIFO).\n";
}

void bonusVIP() {
    cout << "\n===== BONUS: PRIORITY QUEUE WITH VIP =====\n\n";
    PriorityQueueLL pq;
    for (int k = 1; k <= N; k++) pq.insert(makeRecord(k));
    cout << "--- Now inserting VIP record ---\n";
    pq.insert(makeVIP());
    Record r;
    pq.serve(r);
    cout << "First served: "; printRecord(r); cout << "\n";
}

// =========================================================
// PART 3: Deque using doubly linked list
// =========================================================
struct DNode {
    Record data;
    DNode *prev, *next;
};

class Deque {
    DNode *head, *tail;
    int count;
public:
    Deque() : head(NULL), tail(NULL), count(0) {}
    ~Deque() { while (!isEmpty()) { Record r; deleteFront(r, false); } }

    bool isEmpty() const { return head == NULL; }

    void insertFront(const Record &r) {
        DNode *n = new DNode;
        n->data = r; n->prev = NULL; n->next = head;
        if (head) head->prev = n; else tail = n;
        head = n;
        count++;
        cout << "insertFront(" << r.id << ")\n";
        display();
    }

    void insertRear(const Record &r) {
        DNode *n = new DNode;
        n->data = r; n->next = NULL; n->prev = tail;
        if (tail) tail->next = n; else head = n;
        tail = n;
        count++;
        cout << "insertRear(" << r.id << ")\n";
        display();
    }

    bool deleteFront(Record &out, bool verbose = true) {
        if (isEmpty()) { if (verbose) cout << "UNDERFLOW: deque is empty.\n"; return false; }
        DNode *t = head;
        out = t->data;
        head = head->next;
        if (head) head->prev = NULL; else tail = NULL;
        delete t;
        count--;
        if (verbose) { cout << "deleteFront() removed: "; printRecord(out); cout << "\n"; display(); }
        return true;
    }

    bool deleteRear(Record &out, bool verbose = true) {
        if (isEmpty()) { if (verbose) cout << "UNDERFLOW: deque is empty.\n"; return false; }
        DNode *t = tail;
        out = t->data;
        tail = tail->prev;
        if (tail) tail->next = NULL; else head = NULL;
        delete t;
        count--;
        if (verbose) { cout << "deleteRear() removed: "; printRecord(out); cout << "\n"; display(); }
        return true;
    }

    void display() const {
        if (isEmpty()) { cout << "Deque is empty.\n"; return; }
        cout << "FRONT <-> ";
        for (DNode *p = head; p != NULL; p = p->next)
            cout << p->data.id << " <-> ";
        cout << "REAR   (size " << count << ")\n";
    }
};

void part3() {
    cout << "\n===== PART 3: DEQUE (Doubly Linked List) =====\n";
    Deque d;
    Record r;
    cout << "\n--- Insert all " << N << " records at the REAR ---\n";
    for (int k = 1; k <= N; k++) d.insertRear(makeRecord(k));

    cout << "\n--- Insert VIP record at the FRONT ---\n";
    d.insertFront(makeVIP());

    cout << "\n--- Delete the most recent original record from the REAR ---\n";
    d.deleteRear(r);

    cout << "\n--- Demonstrating both ends ---\n";
    d.deleteFront(r);
    d.insertRear(makeRecord(N));
    d.insertFront(makeVIP());
    d.deleteRear(r);
}

// =========================================================
// PART 4: Linear search and binary search (array)
// =========================================================
int linearSearch(Record arr[], int n, int key, int &comparisons) {
    comparisons = 0;
    for (int i = 0; i < n; i++) {
        comparisons++;
        if (arr[i].id == key) return i;
    }
    return -1;
}

void selectionSortById(Record arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++)
            if (arr[j].id < arr[minIdx].id) minIdx = j;
        if (minIdx != i) { Record t = arr[i]; arr[i] = arr[minIdx]; arr[minIdx] = t; }
    }
}

int binarySearch(Record arr[], int n, int key, int &comparisons) {
    int low = 0, high = n - 1, iter = 0;
    comparisons = 0;
    while (low <= high) {
        int mid = (low + high) / 2;
        iter++;
        comparisons++;
        cout << "  Iteration " << iter << ": low = " << low << ", mid = " << mid
             << ", high = " << high << "  (arr[mid].id = " << arr[mid].id << ")\n";
        if (arr[mid].id == key) return mid;
        else if (arr[mid].id < key) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}

void part4() {
    cout << "\n===== PART 4: SEARCHING =====\n";
    Record arr[20];
    for (int k = 1; k <= N; k++) arr[k - 1] = makeRecord(k);

    cout << "\nOriginal array:\n";
    for (int i = 0; i < N; i++) { cout << "  [" << i << "] "; printRecord(arr[i]); cout << "\n"; }

    int cmp, idx;
    cout << "\n--- A. LINEAR SEARCH ---\n";
    idx = linearSearch(arr, N, SEARCH_ID, cmp);
    cout << "Linear search for ID " << SEARCH_ID << ": ";
    if (idx >= 0) { cout << "FOUND at index " << idx << " -> "; printRecord(arr[idx]); cout << "\n"; }
    else cout << "NOT FOUND\n";
    cout << "Comparisons: " << cmp << "\n";
    int linExist = cmp;

    idx = linearSearch(arr, N, MISSING_ID, cmp);
    cout << "\nLinear search for ID " << MISSING_ID << ": " << (idx >= 0 ? "FOUND" : "NOT FOUND") << "\n";
    cout << "Comparisons: " << cmp << "\n";
    int linMissing = cmp;

    cout << "\n--- B. BINARY SEARCH (array sorted by ID) ---\n";
    selectionSortById(arr, N);
    cout << "Sorted array IDs: ";
    for (int i = 0; i < N; i++) cout << arr[i].id << " ";
    cout << "\n";

    cout << "\nBinary search for ID " << SEARCH_ID << ":\n";
    idx = binarySearch(arr, N, SEARCH_ID, cmp);
    if (idx >= 0) { cout << "FOUND at index " << idx << " -> "; printRecord(arr[idx]); cout << "\n"; }
    else cout << "NOT FOUND\n";
    cout << "Comparisons: " << cmp << "\n";
    int binExist = cmp;

    cout << "\nBinary search for ID " << MISSING_ID << ":\n";
    idx = binarySearch(arr, N, MISSING_ID, cmp);
    cout << (idx >= 0 ? "FOUND" : "NOT FOUND") << "\n";
    cout << "Comparisons: " << cmp << "\n";
    int binMissing = cmp;

    cout << "\n--- Summary ---\n";
    cout << "Linear | " << SEARCH_ID << "  | comparisons: " << linExist << "\n";
    cout << "Linear | " << MISSING_ID << "  | comparisons: " << linMissing << "\n";
    cout << "Binary | " << SEARCH_ID << "  | comparisons: " << binExist << "\n";
    cout << "Binary | " << MISSING_ID << "  | comparisons: " << binMissing << "\n";
}

void showParameters() {
    cout << "\n===== PERSONALIZED PARAMETERS =====\n";
    cout << "RR = " << RR << ", T = " << T_DIGIT << ", U = " << U_DIGIT << "\n";
    cout << "N = 8 + (RR mod 5) = " << N << "\n";
    cout << "Record IDs: " << RR * 100 + 1 << " to " << RR * 100 + N << "\n";
    cout << "Priority formula: ((k * (U + 2) + T) mod 3) + 1\n";
    for (int k = 1; k <= N; k++)
        cout << "  k = " << k << " -> ID " << RR * 100 + k << ", priority " << priorityOf(k) << "\n";
    cout << "VIP ID     = " << VIP_ID << " (priority 1)\n";
    cout << "SearchID   = " << SEARCH_ID << "\n";
    cout << "MissingID  = " << MISSING_ID << "\n";
}

// ---------------- Main menu ----------------
int main() {
    int choice = -1;
    do {
        printBanner();
        cout << "PHARMACY SERVICE COUNTER SYSTEM\n";
        cout << "1. Part 1: Queue (Linked List)\n";
        cout << "2. Part 2: Priority Queue (Sorted Linked List)\n";
        cout << "3. Part 3: Deque\n";
        cout << "4. Part 4: Linear and Binary Search\n";
        cout << "5. Show personalized parameters\n";
        cout << "6. Bonus: Priority Queue with VIP\n";
        cout << "0. Exit\n";
        cout << "Enter choice: ";
        if (!(cin >> choice)) break;
        switch (choice) {
            case 1: part1(); break;
            case 2: part2(); break;
            case 3: part3(); break;
            case 4: part4(); break;
            case 5: showParameters(); break;
            case 6: bonusVIP(); break;
            case 0: cout << "Goodbye!\n"; break;
            default: cout << "Invalid choice.\n";
        }
    } while (choice != 0);
    return 0;
}
