Более простой вариант реализации сети Петри

        int[] petry_fishki;

        void init_petry( int sem )
        {
            petry_fishki = new int[] { 1, 0, sem, 0 };
        }

        void petry_move(int from, int to, int n)
        {
            bool moved = false;

            while (!moved)
            {
                lock (petry_fishki)
                {
                    if (petry_fishki[from] >= n)
                    {
                        petry_fishki[from] -= n;
                        petry_fishki[to] += n;
                        moved = true;
                    }
                }

                Thread.Sleep(1);
            }
        }

        void p_crit_enter()
        {
            petry_move(0, 1, 1);
        }

        void p_crit_leave()
        {
            petry_move(1, 0, 1);
        }

        void p_sem_enter()
        {
            petry_move(2, 3, 1);
        }

        void p_sem_leave()
        {
            petry_move(3, 2, 1);
        }

В данной сети связи жестко вбиты в программу как параметры функции. В общем виде это неправильный вариант, но для простейших сетей так можно работать.