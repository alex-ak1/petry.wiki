# Механизмы синхронизации (критическая секция, мьютекс, семафор)
В данной сети реализуется 2 почти одинаковых примитива - критическая секция (узлы 0 и 1) и семафор (узлы 2 и 3). 
<img src="https://github.com/alex-ak1/petry/blob/main/img/petry1.png">

        int[] petry_fishki;
        int[,] petry_in;
        int[,] petry_out;

        void init_petry()
        {
            petry_fishki = new int[4];             

            petry_fishki[0] = 1;
            petry_fishki[2] = 5;

            petry_in = new int[2,2];
            petry_out = new int[2,2];

            petry_out[0, 0] = 1; // Критическая секция
            petry_in [0, 1] = 1; 

            petry_out[1, 1] = 1; // семафор
            petry_in [1, 0] = 1;
        }       

        void petry_move(int move) // указываем не узлы, а сам переход
        {
            bool moved = false;
            int i, l = petry_fishki.Length;

            while (!moved)
            {
                lock (petry_fishki) // внутри сети используется своя собственная критическая секция
                {
                    moved = true;

                    for (i = 0; i < l; i++) // Можем ли переместится?
                        if (petry_fishki[i] < petry_out[move,i])
                            moved = false;

                    if (moved) // Можем, перемешаепмсмя
                        for (i = 0; i < l; i++)
                            petry_fishki[i] = petry_fishki[i] + petry_in[move, i] - petry_out[move, i];
                }

                Thread.Sleep(1);
            }
        }

        void crit_enter()
        {
            petry_move(0); 
        }

        void crit_leave() 
        {
            petry_move(1); 
        }

        void sem_enter()
        {
            petry_move(2); 
        }

        void sem_leave()
        {
            petry_move(3); 
        }

## Принцип работы сетей 
Цепочка пытается совершить ход 0->1, и это получается только у одной цепочки (для критической секции). После перехода фишка оказывается справа. Следующая цепочка пытается также совершить переход, но не может, потому что в левом узле нет фишки.
Первая цепочка отрабатывает и совершает обратный переход, после чего какая-нибудь другая цепочка может захватить себе эту фишку и совершить свой собственный переход.

# более сложный пример
<img src="https://github.com/alex-ak1/petry/blob/main/img/petry2.png"><br/>
<a href="https://github.com/alex-ak1/petry/raw/main/nets/Petri%20net%201.xml">ссылка на сеть</a><br/>
Возможны более сложные варианты синхронизации - к примеру должны произойти все три перехода, чтобы произошел основной переход.