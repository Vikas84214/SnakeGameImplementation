#include <iostream>
#include <vector>
#include <string>
#include <queue>
#include <cstdint>
#include <cstring>

using namespace std;

struct State {
    long long energy;
    int moves;
    uint64_t body_packed;
    uint32_t meta; // phase(3) | dir(2) | poison_rem(2) | poison_dir(3) | len(4) | food(4) | key(4) | poison(4)

    bool operator>(const State& other) const {
        if (energy != other.energy) return energy > other.energy;
        return moves > other.moves;
    }
};

struct Entry {
    uint64_t body;
    uint32_t meta;
    long long energy;
    int moves;
    bool used;
};

class FastHashMap {
    vector<Entry> table;
    size_t mask;

    static inline uint64_t mix(uint64_t a, uint32_t b) {
        uint64_t h = a ^ (static_cast<uint64_t>(b) * 0x9e3779b97f4a7c15ULL);
        h ^= (h >> 30);
        h *= 0xbf58476d1ce4e5b9ULL;
        h ^= (h >> 27);
        h *= 0x94d049bb133111ebULL;
        return h ^ (h >> 31);
    }

public:
    explicit FastHashMap(size_t pow2_size) : table(pow2_size), mask(pow2_size - 1) {}

    inline bool relax(uint64_t body, uint32_t meta, long long energy, int moves) {
        size_t idx = static_cast<size_t>(mix(body, meta)) & mask;
        while (true) {
            Entry& e = table[idx];
            if (!e.used) {
                e.used = true;
                e.body = body;
                e.meta = meta;
                e.energy = energy;
                e.moves = moves;
                return true;
            }
            if (e.body == body && e.meta == meta) {
                if (energy < e.energy || (energy == e.energy && moves < e.moves)) {
                    e.energy = energy;
                    e.moves = moves;
                    return true;
                }
                return false;
            }
            idx = (idx + 1) & mask;
        }
    }

    inline bool is_stale(uint64_t body, uint32_t meta, long long energy, int moves) const {
        size_t idx = static_cast<size_t>(mix(body, meta)) & mask;
        while (true) {
            const Entry& e = table[idx];
            if (!e.used) return false;
            if (e.body == body && e.meta == meta) {
                return (energy > e.energy) || (energy == e.energy && moves > e.moves);
            }
            idx = (idx + 1) & mask;
        }
    }
};

static inline uint32_t pack_meta(int phase, int dir, int p_rem, int p_dir,
                                 int len, int food, int key, int poison) {
    int norm_pdir = (p_rem > 0) ? (p_dir + 1) : 0;
    return static_cast<uint32_t>(phase) |
           (static_cast<uint32_t>(dir) << 3) |
           (static_cast<uint32_t>(p_rem) << 5) |
           (static_cast<uint32_t>(norm_pdir) << 7) |
           (static_cast<uint32_t>(len) << 10) |
           (static_cast<uint32_t>(food) << 14) |
           (static_cast<uint32_t>(key) << 18) |
           (static_cast<uint32_t>(poison) << 22);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int rows, cols, period;
    if (!(cin >> rows >> cols >> period)) return 0;

    long long straight_cost, turn_cost, mud_cost;
    cin >> straight_cost >> turn_cost >> mud_cost;

    char grid[10][10];
    for (int r = 1; r <= rows; ++r) {
        string s;
        cin >> s;
        for (int c = 1; c <= cols; ++c) {
            grid[r][c] = s[c - 1];
        }
    }

    int k;
    cin >> k;
    uint64_t init_body = 0;
    int r0 = 0, c0 = 0, r1 = 0, c1 = 0;
    for (int i = 0; i < k; ++i) {
        int r, c;
        cin >> r >> c;
        if (i == 0) { r0 = r; c0 = c; }
        if (i == 1) { r1 = r; c1 = c; }
        uint64_t byte_val = static_cast<uint64_t>((r << 4) | c);
        init_body |= (byte_val << (i * 8));
    }

    const int dr[4] = {-1, 1, 0, 0};
    const int dc[4] = {0, 0, -1, 1};

    int init_dir = 3;
    if (k >= 2) {
        for (int d = 0; d < 4; ++d) {
            if (r1 + dr[d] == r0 && c1 + dc[d] == c0) {
                init_dir = d;
                break;
            }
        }
    }

    int food_id[10][10];
    int poison_id[10][10];
    int exit_r = -1, exit_c = -1;
    int num_food = 0, num_poison = 0;

    for (int r = 1; r <= rows; ++r) {
        for (int c = 1; c <= cols; ++c) {
            food_id[r][c] = -1;
            poison_id[r][c] = -1;
            char ch = grid[r][c];
            if (ch == 'f') food_id[r][c] = num_food++;
            else if (ch == 'p') poison_id[r][c] = num_poison++;
            else if (ch == 'E') { exit_r = r; exit_c = c; }
        }
    }

    int full_food_mask = (1 << num_food) - 1;

    FastHashMap dist(1 << 20); // 1M slots, zero dynamic rehashing
    priority_queue<State, vector<State>, greater<State>> pq;

    uint32_t init_meta = pack_meta(0, init_dir, 0, -1, k, 0, 0, 0);
    dist.relax(init_body, init_meta, 0, 0);
    pq.push(State{0, 0, init_body, init_meta});

    while (!pq.empty()) {
        State cur = pq.top();
        pq.pop();

        if (dist.is_stale(cur.body_packed, cur.meta, cur.energy, cur.moves)) continue;

        uint8_t head_byte = static_cast<uint8_t>(cur.body_packed & 0xFFULL);
        int hr = head_byte >> 4;
        int hc = head_byte & 0x0F;

        int food_mask = (cur.meta >> 14) & 0x0F;
        if (food_mask == full_food_mask && hr == exit_r && hc == exit_c) {
            cout << cur.energy << ' ' << cur.moves;
            return 0;
        }

        int dir = (cur.meta >> 3) & 0x03;
        int p_rem = (cur.meta >> 5) & 0x03;
        int p_dir = ((cur.meta >> 7) & 0x07) - 1;
        int len = (cur.meta >> 10) & 0x0F;
        int key_mask = (cur.meta >> 18) & 0x0F;
        int poison_mask = (cur.meta >> 22) & 0x0F;

        int next_moves = cur.moves + 1;
        int next_phase = next_moves % period;

        for (int d = 0; d < 4; ++d) {
            if ((d ^ dir) == 1) continue;
            if (p_rem > 0 && d != p_dir) continue;

            int nr = hr + dr[d];
            int nc = hc + dc[d];
            if (nr < 1 || nr > rows || nc < 1 || nc > cols) continue;

            char cell = grid[nr][nc];
            if (cell == '#') continue;
            if (cell == 'A' && !(key_mask & 1)) continue;
            if (cell == 'B' && !(key_mask & 2)) continue;
            if (cell == 'C' && !(key_mask & 4)) continue;
            if (cell >= '0' && cell <= '3' && next_phase == (cell - '0')) continue;

            int f_idx = food_id[nr][nc];
            bool eats_food = (f_idx != -1) && !((food_mask >> f_idx) & 1);

            uint8_t target_byte = static_cast<uint8_t>((nr << 4) | nc);
            int check_limit = eats_food ? len : (len - 1);
            bool hit_self = false;
            for (int i = 0; i < check_limit; ++i) {
                uint8_t seg = static_cast<uint8_t>((cur.body_packed >> (i * 8)) & 0xFFULL);
                if (seg == target_byte) {
                    hit_self = true;
                    break;
                }
            }
            if (hit_self) continue;

            long long next_energy = cur.energy + ((d == dir) ? straight_cost : turn_cost);
            if (cell == '~') next_energy += mud_cost;

            int next_len = eats_food ? (len + 1) : len;
            int next_food = eats_food ? (food_mask | (1 << f_idx)) : food_mask;
            int next_key = key_mask;
            if (cell == 'a') next_key |= 1;
            else if (cell == 'b') next_key |= 2;
            else if (cell == 'c') next_key |= 4;

            int p_idx = poison_id[nr][nc];
            bool eats_poison = (p_idx != -1) && !((poison_mask >> p_idx) & 1);
            int next_poison = poison_mask;
            int next_prem = p_rem;
            int next_pdir = p_dir;

            if (eats_poison) {
                next_poison |= (1 << p_idx);
                if (next_len > 2) --next_len;
                next_prem = 2;
                next_pdir = d;
            } else if (next_prem > 0) {
                --next_prem;
            }

            // Shift body left by 8 bits, insert new head at byte 0, mask to next_len bytes
            uint64_t next_body = ((cur.body_packed << 8) | static_cast<uint64_t>(target_byte));
            if (next_len < 8) {
                next_body &= ((1ULL << (next_len * 8)) - 1ULL);
            }

            uint32_t next_meta = pack_meta(next_phase, d, next_prem, next_pdir,
                                           next_len, next_food, next_key, next_poison);

            if (dist.relax(next_body, next_meta, next_energy, next_moves)) {
                pq.push(State{next_energy, next_moves, next_body, next_meta});
            }
        }
    }

    cout << -1;
    return 0;
}
