# GDGOC
CONTOH REPO
#include <iostream>
using namespace std;

int main() {
    int angka_rahasia = 7;
    int batas_tebakan = 3;
    int tebakan;

    cout << "Tebak angka dari 1 sampai 10" << endl;
    cout << "Kamu hanya punya " << batas_tebakan << " kesempatan.\n" << endl;

    for (int kesempatan = 1; kesempatan <= batas_tebakan; kesempatan++) {
        cout << "Tebakan ke-" << kesempatan << ": ";
        cin >> tebakan;

        if (tebakan == angka_rahasia) {
            cout << "Benar! Kamu menang!" << endl;
            break; 
        } else if (tebakan < angka_rahasia) {
            cout << "Terlalu kecil!" << endl;
        } else {
            cout << "Terlalu besar!" << endl;
        }

        if (kesempatan == batas_tebakan) {
            cout << "\nKesempatan habis! Kamu kalah." << endl;
        }
    }

    return 0;
}
