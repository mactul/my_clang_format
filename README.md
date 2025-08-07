# Clang-format

This is my clang-format for my personal coding style.

## Key features:

### Brackets on new lines:
```c
int main(int argc, char* argv[])
{
    if(argc < 2)
    {
        return 0;
    }
    else
    {
        return 1;
    }
}
```

Except for enum, struct, union
```c
struct my_struct {
    int a;
    int b;
};
```

### Pointers aligned to left

```c
char* ptr
```

### Soft 100 columns limit

There is a 100 columns limit, but it's not enforced if it will make the code harder to read.
For example, a comment is not broken until it reaches 200 columns.


### Brackets enforced around a condition or a loop

```c
if(a == 1)
    continue; // wrong
```

```c
if(a == 1)
{
    continue; // good
}
```

This is to prevent bad code modification
```c
if(a == 1)
    printf("How many times do we go here ?");
    continue; // Oops, continue outside the if...
```


### Affectation and macros alignment

```c
#define SOMETHING 45
#define FOO       3

int main(int argc, char* argv[])
{
    uint8_t byte = 0;
    int x        = 3;
    byte        += 2
    x          <<= 5;

    x    = 3;
    byte = 6;
}
```


## Complete example:

```cpp
#define SDL_MAIN_USE_CALLBACKS 1 /* use the callbacks instead of main() */
#include <SDL3/SDL.h>
#include <SDL3/SDL_main.h>
#include <iostream>
#include <memory>
#include <cmath>
#include <functional>
#include "mainclass.hpp"
#include "gui/hero.hpp"
#include "gui/hexagone.hpp"
#include "gui/coin.hpp"
#include "gui/money_text.hpp"

#define BASE_EDGE_SIZE 50

#define BASE_WINDOW_WIDTH  1200
#define BASE_WINDOW_HEIGHT 800

#define BUYING(UNIT_TYPE) (-500 * UNIT_TYPE)


using AppState = struct _app_state {
    MainClass mainclass     = {};
    SDL_Window* window      = nullptr;
    SDL_Renderer* renderer  = nullptr;
    float center_i          = 0.0f;
    float center_j          = 0.0f;
    int selected_old_x      = 0;
    int selected_old_y      = 0;
    int selected_new_x      = 0;
    int selected_new_y      = 0;
    float zoom              = 0.0f;
    bool left_click_pressed = false;
    bool jumping_up         = false;
    enum TILE_COLOR winner  = TILE_FREE;
};


static const SDL_FColor green_out              = {.r = 0.1, .g = 0.4, .b = 0.0, .a = 1.0};
static const SDL_FColor green_center           = {.r = 0.1, .g = 0.35, .b = 0.0, .a = 1.0};
static const SDL_FColor green_out_disconnected = {.r = 0.05, .g = 0.27, .b = 0.0, .a = 1.0};


static const SDL_FColor red_out              = {.r = 0.7, .g = 0.3, .b = 0.1, .a = 1.0};
static const SDL_FColor red_center           = {.r = 0.65, .g = 0.15, .b = 0.05, .a = 1.0};
static const SDL_FColor red_out_disconnected = {.r = 0.55, .g = 0.15, .b = 0.0, .a = 1.0};

static const SDL_FColor yellow_out              = {.r = 0.7, .g = 0.7, .b = 0.1, .a = 1.0};
static const SDL_FColor yellow_center           = {.r = 0.7, .g = 0.60, .b = 0.05, .a = 1.0};
static const SDL_FColor yellow_out_disconnected = {.r = 0.68, .g = 0.53, .b = 0.0, .a = 1.0};


static const SDL_FColor brown_out              = {.r = 0.55, .g = 0.35, .b = 0.2, .a = 1.0};
static const SDL_FColor brown_center           = {.r = 0.45, .g = 0.30, .b = 0.15, .a = 1.0};
static const SDL_FColor brown_out_disconnected = {.r = 0.40, .g = 0.25, .b = 0.10, .a = 1.0};


static const SDL_FColor lightgreen_out              = {.r = 0.3, .g = 0.65, .b = 0.0, .a = 1.0};
static const SDL_FColor lightgreen_center           = {.r = 0.3, .g = 0.55, .b = 0.0, .a = 1.0};
static const SDL_FColor lightgreen_out_disconnected = {.r = 0.25, .g = 0.47, .b = 0.0, .a = 1.0};

static const SDL_FColor grey_out    = {.r = 0.25, .g = 0.25, .b = 0.25, .a = 1.0};
static const SDL_FColor grey_center = {.r = 0.20, .g = 0.20, .b = 0.20, .a = 1.0};


Uint32 timer_callback(void* appstate, SDL_TimerID timerID __attribute__((unused)), Uint32 interval)
{
    AppState* as = static_cast<AppState*>(appstate);

    as->jumping_up = !as->jumping_up;

    SDL_Event event = {.type = SDL_EVENT_WINDOW_EXPOSED};

    SDL_PushEvent(&event);

    return interval;
}

void set_drawing_color(SDL_Renderer* renderer, enum TILE_COLOR color)
{
    switch(color)
    {
        case TILE_OCEAN:
            SDL_SetRenderDrawColor(renderer, 50, 125, 160, SDL_ALPHA_OPAQUE);
            break;
        case TILE_FREE:
            SDL_SetRenderDrawColor(renderer, 64, 64, 64, SDL_ALPHA_OPAQUE);
            break;
        case TILE_GREEN:
            SDL_SetRenderDrawColor(renderer, 25, 102, 0, SDL_ALPHA_OPAQUE);
            break;
        case TILE_RED:
            SDL_SetRenderDrawColor(renderer, 179, 77, 26, SDL_ALPHA_OPAQUE);
            break;
        case TILE_LIGHT_GREEN:
            SDL_SetRenderDrawColor(renderer, 77, 166, 0, SDL_ALPHA_OPAQUE);
            break;
        case TILE_BROWN:
            SDL_SetRenderDrawColor(renderer, 140, 89, 51, SDL_ALPHA_OPAQUE);
            break;
        case TILE_YELLOW:
            SDL_SetRenderDrawColor(renderer, 185, 179, 20, SDL_ALPHA_OPAQUE);
            break;
    }
}


SDL_AppResult SDL_AppIterate(void* appstate)
{
    int w        = BASE_WINDOW_WIDTH;
    int h        = BASE_WINDOW_HEIGHT;
    AppState* as = static_cast<AppState*>(appstate);

    int edge_size = 2 * static_cast<int>(BASE_EDGE_SIZE * as->zoom / 2);

    SDL_GetRenderOutputSize(as->renderer, &w, &h);

    SDL_SetRenderDrawColor(as->renderer, 50, 125, 160, SDL_ALPHA_OPAQUE);
    SDL_RenderClear(as->renderer);

    bool draw_after            = false;
    std::shared_ptr<Unit> unit = nullptr;
    int move_x                 = 0;
    int move_y                 = 0;

    static int selected_i = 0;
    static int selected_j = 0;

    if(!as->left_click_pressed && (as->selected_old_x != as->selected_new_x || as->selected_old_y != as->selected_new_y))
    {
        int i        = get_hex_pos_i(as->selected_new_y, as->center_i, edge_size, h / 2);
        int j        = get_hex_pos_j(as->selected_new_x, i, as->center_j, edge_size, w / 2);
        bool success = false;

        as->mainclass.save();
        if(selected_i == BUYING(VILLAGER) && selected_j == BUYING(VILLAGER))
        {
            success = as->mainclass.map.buy_unit(i, j, VILLAGER, as->mainclass.get_house_playing());
        }
        else if(selected_i == BUYING(PIKEMEN) && selected_j == BUYING(PIKEMEN))
        {
            success = as->mainclass.map.buy_unit(i, j, PIKEMEN, as->mainclass.get_house_playing());
        }
        else if(selected_i == BUYING(TOWER) && selected_j == BUYING(TOWER))
        {
            success = as->mainclass.map.buy_unit(i, j, TOWER, as->mainclass.get_house_playing());
        }
        else if(selected_i == BUYING(KNIGHT) && selected_j == BUYING(KNIGHT))
        {
            success = as->mainclass.map.buy_unit(i, j, KNIGHT, as->mainclass.get_house_playing());
        }
        else if(selected_i == BUYING(HERO) && selected_j == BUYING(HERO))
        {
            success = as->mainclass.map.buy_unit(i, j, HERO, as->mainclass.get_house_playing());
        }
        else
        {
            success = as->mainclass.map.move_unit(selected_i, selected_j, i, j);
        }

        if(success)
        {
            as->selected_old_x = as->selected_new_x;
            as->selected_old_y = as->selected_new_y;
            selected_i         = 0;
            selected_j         = 0;
            as->mainclass.map.diffuse_houses_connections();
            as->winner = as->mainclass.map.get_winner();
        }
        else
        {
            as->mainclass.destroy_last_save();
            as->selected_new_x = as->selected_old_x;
            as->selected_new_y = as->selected_old_y;
            selected_i         = 0;
            selected_j         = 0;
        }
    }

    for(unsigned int i = 0; i < as->mainclass.map.get_y_size(); i++)
    {
        for(unsigned int j = 0; j < as->mainclass.map.get_x_size(i); j++)
        {
            SDL_FColor out_color    = grey_out;
            SDL_FColor center_color = grey_center;
            struct _case hex        = as->mainclass.map.get_case(i, j);
            switch(hex.color)
            {
                case TILE_OCEAN:
                    continue;
                case TILE_FREE:
                    out_color    = grey_out;
                    center_color = grey_center;
                    break;
                case TILE_GREEN:
                    out_color    = hex.connected_to_house_nb != -1 ? green_out : green_out_disconnected;
                    center_color = green_center;
                    break;
                case TILE_RED:
                    out_color    = hex.connected_to_house_nb != -1 ? red_out : red_out_disconnected;
                    center_color = red_center;
                    break;
                case TILE_LIGHT_GREEN:
                    out_color    = hex.connected_to_house_nb != -1 ? lightgreen_out : lightgreen_out_disconnected;
                    center_color = lightgreen_center;
                    break;
                case TILE_BROWN:
                    out_color    = hex.connected_to_house_nb != -1 ? brown_out : brown_out_disconnected;
                    center_color = brown_center;
                    break;
                case TILE_YELLOW:
                    out_color    = hex.connected_to_house_nb != -1 ? yellow_out : yellow_out_disconnected;
                    center_color = yellow_center;
                    break;
            }
            int x = get_hex_pos_x(i, j, as->center_j, edge_size, w / 2);
            int y = get_hex_pos_y(i, as->center_i, edge_size, h / 2);

            draw_hexagone(as->renderer, x, y, edge_size, out_color, center_color);


            if(as->left_click_pressed
               && SDL_abs(x - as->selected_old_x) < edge_size / 2
               && SDL_abs(y - as->selected_old_y) < 2 * edge_size / 3
               && hex.unit != nullptr
               && hex.unit->is_movable()
               && hex.unit_can_move)
            {
                move_x     = as->selected_new_x;
                move_y     = as->selected_new_y;
                draw_after = true;
                unit       = hex.unit;
                selected_i = static_cast<int>(i);
                selected_j = static_cast<int>(j);
                continue;
            }

            if(hex.unit != nullptr)
            {
                hex.unit->draw(as->renderer, x, y - 6 * as->jumping_up * hex.unit_can_move * hex.unit->is_movable(), edge_size, false);
                if(hex.unit->is(HOUSE))
                {
                    draw_coin_tower(
                        as->renderer, x - edge_size / 2, y + edge_size / 4, edge_size / 10, as->mainclass.map.get_money_stored_at(i, j)
                    );
                }
            }
        }
    }

    SDL_FRect rect = {.x = static_cast<float>(w) / 2.0f - 350.0f, .y = static_cast<float>(h) - 100.0f, .w = 700, .h = 100};
    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
    SDL_RenderFillRect(as->renderer, &rect);
    rect.x += 4.0f;
    rect.w -= 8.0f;
    rect.y += 4.0f;
    rect.h -= 4.0f;
    set_drawing_color(as->renderer, as->mainclass.get_current_color());
    SDL_RenderFillRect(as->renderer, &rect);

    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);

    int total_province_money = as->mainclass.get_current_province_total_money();

    int k = 0;
    for(int id = VILLAGER; id <= HERO; id++)
    {
        std::shared_ptr<Unit> temp_unit = create_unit(static_cast<enum UNIT>(id));
        if(temp_unit == nullptr || !temp_unit->is_buyable())
        {
            continue;
        }
        int x = w / 2 - 300 + 90 * k;
        int y = h - 20;
        temp_unit->draw(as->renderer, x, y - 37, 56, total_province_money < temp_unit->get_buy_cost());
        draw_int(as->renderer, x - 18, y, temp_unit->get_buy_cost());
        draw_coin_tower(as->renderer, x + 10, y + 5, 6, 3);

        if(total_province_money >= temp_unit->get_buy_cost()
           && as->left_click_pressed
           && SDL_abs(x - as->selected_old_x) < 20
           && SDL_abs(y - 37 - as->selected_old_y) < 50)
        {
            draw_after = true;
            unit       = temp_unit;
            move_x     = as->selected_new_x;
            move_y     = as->selected_new_y;
            selected_i = BUYING(id);
            selected_j = BUYING(id);
        }
        k++;
    }

    draw_money_text(as->renderer, w / 2 + 230, h - 40, total_province_money, as->mainclass.get_current_province_delta_money());
    draw_coin_tower(as->renderer, w / 2 + 250, h - 30, 10, 5);
    draw_house(as->renderer, w / 2 + 300, h - 40, 40, false);

    rect = {.x = static_cast<float>(3 * w / 4 + 175) - 50.0f, .y = static_cast<float>(h) - 75.0f, .w = 100, .h = 50};
    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
    SDL_RenderFillRect(as->renderer, &rect);
    rect.x += 4.0f;
    rect.w -= 8.0f;
    rect.y += 4.0f;
    rect.h -= 8.0f;
    SDL_SetRenderDrawColor(as->renderer, 173, 135, 0, SDL_ALPHA_OPAQUE);
    SDL_RenderFillRect(as->renderer, &rect);
    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
    SDL_RenderDebugText(as->renderer, static_cast<float>(3 * w / 4 + 175 - 32), static_cast<float>(h - 55), "END TURN");

    rect = {.x = static_cast<float>(w / 4 - 175) - 50.0f, .y = static_cast<float>(h) - 75.0f, .w = 100, .h = 50};
    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
    SDL_RenderFillRect(as->renderer, &rect);
    rect.x += 4.0f;
    rect.w -= 8.0f;
    rect.y += 4.0f;
    rect.h -= 8.0f;
    SDL_SetRenderDrawColor(as->renderer, 173, 135, 0, SDL_ALPHA_OPAQUE);
    SDL_RenderFillRect(as->renderer, &rect);
    SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
    SDL_RenderDebugText(as->renderer, static_cast<float>(w / 4 - 175 - 17), static_cast<float>(h - 55), "UNDO");


    if(draw_after)
    {
        if(unit != nullptr)
        {
            unit->draw(as->renderer, move_x, move_y, edge_size, false);
        }
    }

    if(as->winner != TILE_FREE)
    {
        rect = {.x = 100.0f, .y = 100.0f, .w = float(w) - 200.0f, .h = float(h) - 250.0f};
        SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
        SDL_RenderFillRect(as->renderer, &rect);
        rect.x += 4.0f;
        rect.w -= 8.0f;
        rect.y += 4.0f;
        rect.h -= 8.0f;
        set_drawing_color(as->renderer, as->winner);
        SDL_RenderFillRect(as->renderer, &rect);

        SDL_SetRenderDrawColor(as->renderer, 255, 255, 255, SDL_ALPHA_OPAQUE);
        draw_hero(as->renderer, w / 2, h / 2, 50, false);
    }

    SDL_RenderPresent(as->renderer);

    return SDL_APP_CONTINUE;
}

SDL_AppResult SDL_AppInit(void** appstate, int argc, char* argv[])
{
    if(!SDL_SetAppMetadata("konkr", "0.0", "io.konkr.copy"))
    {
        return SDL_APP_FAILURE;
    }

    for(int i = 0; i < SDL_GetNumVideoDrivers(); i++)
    {
        if(strcmp(SDL_GetVideoDriver(i), "wayland") == 0)
        {
            SDL_SetHintWithPriority(SDL_HINT_VIDEO_DRIVER, "wayland,x11", SDL_HINT_DEFAULT);
            break;
        }
    }

    SDL_SetHintWithPriority(SDL_HINT_VIDEO_ALLOW_SCREENSAVER, "1", SDL_HINT_OVERRIDE);

    if(!SDL_Init(SDL_INIT_VIDEO))
    {
        std::cerr << "Couldn't initialize SDL: " << SDL_GetError() << std::endl;
        return SDL_APP_FAILURE;
    }

    AppState* as = new AppState();
    if(!as)
    {
        return SDL_APP_FAILURE;
    }

    *appstate = as;

    as->zoom = 1;

    if(!as->mainclass.map.load_map(argc == 2 ? argv[1] : "levels/level1.map"))
    {
        std::cerr << "Couldn't load map: " << (argc == 2 ? argv[1] : "levels/level1.map") << std::endl;
        return SDL_APP_FAILURE;
    }


    as->center_i = static_cast<float>(as->mainclass.map.get_y_size() - 1) / 2.0f;
    float max_j  = 0;
    for(size_t i = 0; i < as->mainclass.map.get_y_size(); i++)
    {
        float j = static_cast<float>(as->mainclass.map.get_x_size(i)) + 0.5f * static_cast<float>(i % 2);
        if(j > max_j)
        {
            max_j = j;
        }
    }
    as->center_j = static_cast<float>(max_j - 2) / 2.0f;

    if(!SDL_CreateWindowAndRenderer("konkr", BASE_WINDOW_WIDTH, BASE_WINDOW_HEIGHT, 0, &as->window, &as->renderer))
    {
        return SDL_APP_FAILURE;
    }

    SDL_SetWindowResizable(as->window, true);
    SDL_SetWindowMinimumSize(as->window, 900, 400);
    SDL_SetRenderDrawBlendMode(as->renderer, SDL_BLENDMODE_BLEND);
    SDL_SetHintWithPriority(SDL_HINT_MAIN_CALLBACK_RATE, "waitevent", SDL_HINT_OVERRIDE);

    SDL_AddTimer(300, timer_callback, as);

    return SDL_APP_CONTINUE;
}

SDL_AppResult SDL_AppEvent(void* appstate, SDL_Event* event)
{
    AppState* as = static_cast<AppState*>(appstate);

    int w = BASE_WINDOW_WIDTH;
    int h = BASE_WINDOW_HEIGHT;
    SDL_GetRenderOutputSize(as->renderer, &w, &h);

    static float f1_x  = 0;
    static float f1_y  = 0;
    static float f1_dx = 0;
    static float f1_dy = 0;

    switch(event->type)
    {
        case SDL_EVENT_QUIT:
            return SDL_APP_SUCCESS;
            break;
        case SDL_EVENT_MOUSE_WHEEL:
            as->zoom *= static_cast<float>(std::exp(0.1 * event->wheel.y));
            if(as->zoom < 0.3)
            {
                as->zoom = 0.3;
            }
            if(as->zoom > 6)
            {
                as->zoom = 6;
            }
            break;
        case SDL_EVENT_FINGER_MOTION:
            if(event->tfinger.fingerID == 1)
            {
                f1_x  = event->tfinger.x;
                f1_y  = event->tfinger.y;
                f1_dx = event->tfinger.dx;
                f1_dy = event->tfinger.dy;
            }
            else if(event->tfinger.fingerID == 2)
            {
                float v1x = f1_x - event->tfinger.x;
                float v1y = f1_y - event->tfinger.y;
                float v2x = v1x + f1_dx - event->tfinger.dx;
                float v2y = v1y + f1_dy - event->tfinger.dy;

                float n1 = v1x * v1x + v1y * v1y;
                float n2 = v2x * v2x + v2y * v2y;

                as->zoom *= static_cast<float>(std::exp(5 * (n2 - n1)));

                if(as->zoom < 0.3)
                {
                    as->zoom = 0.3;
                }
                if(as->zoom > 6)
                {
                    as->zoom = 6;
                }

                if(f1_dx > 0.002 && event->tfinger.dx > 0.002)
                {
                    as->center_j -= 0.05;
                }
                else if(f1_dx < -0.002 && event->tfinger.dx < -0.002)
                {
                    as->center_j += 0.05;
                }

                if(f1_dy > 0.002 && event->tfinger.dy > 0.002)
                {
                    as->center_i -= 0.05;
                }
                else if(f1_dy < -0.002 && event->tfinger.dy < -0.002)
                {
                    as->center_i += 0.05;
                }
            }
            break;
        case SDL_EVENT_KEY_DOWN:
            switch(event->key.key)
            {
                case SDLK_LEFT:
                    as->center_j -= 0.5;
                    break;
                case SDLK_RIGHT:
                    as->center_j += 0.5;
                    break;
                case SDLK_UP:
                    as->center_i -= 0.5;
                    break;
                case SDLK_DOWN:
                    as->center_i += 0.5;
                    break;
            }
            break;
        case SDL_EVENT_MOUSE_BUTTON_DOWN:
            if(event->button.button == SDL_BUTTON_LEFT)
            {
                if(event->button.x > static_cast<float>(3 * w / 4 + 175) - 50.0f
                   && event->button.x < static_cast<float>(3 * w / 4 + 175) + 50.0f
                   && event->button.y > static_cast<float>(h) - 75.0f
                   && event->button.y < static_cast<float>(h) - 25.0f)
                {
                    as->mainclass.save();
                    as->mainclass.next_turn();
                    break;
                }
                if(event->button.x > static_cast<float>(w / 4 - 175) - 50.0f
                   && event->button.x < static_cast<float>(w / 4 - 175) + 50.0f
                   && event->button.y > static_cast<float>(h) - 75.0f
                   && event->button.y < static_cast<float>(h) - 25.0f)
                {
                    as->mainclass.undo();
                    break;
                }
                as->left_click_pressed = true;
                as->selected_old_x     = static_cast<int>(event->button.x);
                as->selected_old_y     = static_cast<int>(event->button.y);
                as->selected_new_x     = as->selected_old_x;
                as->selected_new_y     = as->selected_old_y;
            }
            break;
        case SDL_EVENT_MOUSE_BUTTON_UP:
            if(event->button.button == SDL_BUTTON_LEFT)
            {
                as->left_click_pressed = false;
            }
            break;
        case SDL_EVENT_MOUSE_MOTION:
            if(as->left_click_pressed)
            {
                as->selected_new_x = static_cast<int>(event->motion.x);
                as->selected_new_y = static_cast<int>(event->motion.y);
            }
        default:
            break;
    }
    return SDL_APP_CONTINUE;
}

void SDL_AppQuit(void* appstate, SDL_AppResult result __attribute__((unused)))
{
    if(appstate != nullptr)
    {
        AppState* as = static_cast<AppState*>(appstate);
        SDL_DestroyRenderer(as->renderer);
        SDL_DestroyWindow(as->window);
        delete as;
    }
}
```