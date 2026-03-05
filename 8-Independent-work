#include <iostream>
    using namespace std;

    int main() {
        setlocale(LC_ALL, "Russian");
        string rus[7] = { "Дом", "Дорога","Книга","Стол","Окно","Дерево","Вода" };
        string eng[7] = { "house","road","book","table","window","tree","water" };
        int menuChoice;
        int wordNum;
        while (true) {
            cout << "\n[+] Переводчик\n";
            cout << "[1] Русские слова \n";
            cout << "[2] Английские слова \n";
            cout << "[3] Выйти\n";
            cout << "Ваш выбор: ";
            cin >> menuChoice;

            switch (menuChoice) {
            case 1:
                cout << "\n[+] Список русских слов:\n";
                for (int i = 0; i < 7; i++) {
                    cout << "[" << (i + 1) << "]" << rus[i] << endl;
                }
                cout << "Выберите номер слова: ";
                cin >> wordNum;

                if (wordNum >= 1 && wordNum <= 7) {
                    cout << "[+] Перевод: " << rus[wordNum - 1]
                        << "->" << eng[wordNum - 1] << endl;
                }
                else {
                    cout << "Ошибка: нет такого номера!" << endl;
                }
                break;

            case 2:
                cout << "\n[+] Список русских слов:\n";
                for (int i = 0; i < 7; i++) {
                    cout << "[" << (i + 1) << "]" << eng[i] << endl;
                }
                cout << "Выберите номер слова: ";
                cin >> wordNum;

                if (wordNum >= 1 && wordNum <= 7) {
                    cout << "[+] Перевод: " << eng[wordNum - 1]
                        << "->" << rus[wordNum - 1] << endl;
                }
                else {
                    cout << "Ошибка: нет такого номера!" << endl;
                }
                break;

            case 3:
                cout << "До свидания!" << endl;
                return 0;

            default:
                cout << "Ошибка: выберите 1, 2 или 3" << endl;
                break;
            }
        }
        return 0;
    }
