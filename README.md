# Pirate-Jump

import pygame
import sys
import random
import math

pygame.init()

# CONFIGURAÇÕES
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Pirate Jump")

clock = pygame.time.Clock()
FPS = 60
GRAVITY = 0.4

#Conversão de pixels para metros (ajuste à vontade)
PX_PER_M = 50  # 50px = 1m

# SOM COLETA DE MOEDA
try:
    coin_sound = pygame.mixer.Sound(r"C:\Users\arian\Downloads\PirateJump/coin-257878.mp3")
    coin_sound.set_volume(0.5)
except:
    coin_sound = None


# SOM DO PULO
try:
    jump_sound = pygame.mixer.Sound(r"C:\Users\arian\Downloads\PirateJump/jump.mp3")
    jump_sound.set_volume(0.2)  # volume (0.0 a 1.0)
except:
    jump_sound = None

# CARREGANDO IMAGENS DO PLAYER
try:
    player_idle = pygame.image.load(
        r"C:\Users\arian\Downloads\Treasure Hunters\Treasure Hunters\Captain Clown Nose\Sprites\Captain Clown Nose\Captain Clown Nose without Sword\01-Idle\Idle 01.png"
    ).convert_alpha()
    player_run1 = pygame.image.load(
        r"C:\Users\arian\Downloads\Treasure Hunters\Treasure Hunters\Captain Clown Nose\Sprites\Captain Clown Nose\Captain Clown Nose without Sword\02-Run\Run 01.png"
    ).convert_alpha()
    player_run2 = pygame.image.load(
        r"C:\Users\arian\Downloads\Treasure Hunters\Treasure Hunters\Captain Clown Nose\Sprites\Captain Clown Nose\Captain Clown Nose without Sword\02-Run\Run 02.png"
    ).convert_alpha()
except:
    player_idle = pygame.Surface((50, 70))
    player_idle.fill((255, 0, 0))
    player_run1 = player_idle
    player_run2 = player_idle

# ESCALA
scale_factor = 1.5
player_idle = pygame.transform.scale(player_idle, (int(player_idle.get_width() * scale_factor), int(player_idle.get_height() * scale_factor)))
player_run1 = pygame.transform.scale(player_run1, (int(player_run1.get_width() * scale_factor), int(player_run1.get_height() * scale_factor)))
player_run2 = pygame.transform.scale(player_run2, (int(player_run2.get_width() * scale_factor), int(player_run2.get_height() * scale_factor)))


# FLIPADO PARA ESQUERDA
player_idle_left = pygame.transform.flip(player_idle, True, False)
player_run1_left = pygame.transform.flip(player_run1, True, False)
player_run2_left = pygame.transform.flip(player_run2, True, False)


font = pygame.font.SysFont("Arial", 30)
game_over_font = pygame.font.SysFont("Arial", 80)
game_over_sub_font = pygame.font.SysFont("Arial", 40)
game_over_timer = 0
game_over_alpha = 0
fade_speed = 5


# NUVENS
cloud_layers = [
    {"x": 200, "y": 150, "size": 60, "speed": 0.5},
    {"x": 500, "y": 100, "size": 50, "speed": 0.3},
    {"x": 350, "y": 180, "size": 70, "speed": 0.2},
    {"x": 100, "y": 130, "size": 40, "speed": 0.15},
    {"x": 650, "y": 160, "size": 55, "speed": 0.25}
]

def draw_sun(surface):
    for i in range(50, 0, -1):
        color = (255, 255 - i*3, 50)
        pygame.draw.circle(surface, color, (100, 100), i)

def draw_moon(surface):
    pygame.draw.circle(surface, (230, 230, 230), (700, 100), 40)
    pygame.draw.circle(surface, (0, 0, 80), (715, 90), 30)

def draw_cloud(surface, x, y, size=30):
    offsets = [(-size//2, 0), (0, 0), (size//2, 0), (-size//4, -size//3), (size//4, -size//4)]
    for ox, oy in offsets:
        pygame.draw.ellipse(surface, (255, 255, 255), (x+ox, y+oy, size, int(size*0.6)))

def draw_bird(surface, x, y):
    pygame.draw.line(surface, (0,0,0), (x, y), (x+15, y-10), 2)
    pygame.draw.line(surface, (0,0,0), (x+15, y-10), (x+30, y), 2)

def draw_stars(surface):
    for _ in range(30):
        x, y = random.randint(0, WIDTH), random.randint(0, HEIGHT//2)
        pygame.draw.circle(surface, (255, 255, 255), (x, y), 2)

def update_clouds():
    for cloud in cloud_layers:
        cloud["x"] += cloud["speed"]
        if cloud["x"] - cloud["size"] > WIDTH:
            cloud["x"] = -cloud["size"]

def draw_all_clouds(surface):
    for cloud in cloud_layers:
        draw_cloud(surface, cloud["x"], cloud["y"], cloud["size"])

# FUNDO DINÂMICO (baseado em METROS)
# Fases: 0–200m = dia azul | 200–600m = pôr-do-sol | >600m = noite

def draw_background(surface, altitude_m):
    update_clouds()
    if altitude_m < 100:      #até 200m
        surface.fill((135, 206, 235))
        draw_sun(surface)
        draw_all_clouds(surface)
    elif altitude_m < 200:    #200m a 600m
        surface.fill((255, 140, 0))
        draw_all_clouds(surface)
        draw_bird(surface, 300, 200)
        draw_bird(surface, 500, 250)
    else:                     #acima de 600m
        surface.fill((0, 0, 80))
        draw_moon(surface)
        draw_all_clouds(surface)
        draw_stars(surface)

# HUD simples para mostrar altitude
hud_font = pygame.font.SysFont("Arial", 28)


def draw_hud(surface, altitude_m):
    txt = hud_font.render(f"{altitude_m}", True, (255, 255, 255))
    shadow = hud_font.render(f"{altitude_m}", True, (0, 0, 0))

    # posição canto inferior esquerdo
    x, y = 20, HEIGHT - 40

    surface.blit(shadow, (x + 2, y + 2))
    surface.blit(txt, (x, y))

# CLASSES
class Player(pygame.sprite.Sprite):
    def __init__(self):
        super().__init__()
        self.frames = [player_idle, player_run1, player_run2]
        self.frames_left = [player_idle_left, player_run1_left, player_run2_left]
        self.index = 0
        self.image = self.frames[self.index]
        self.rect = self.image.get_rect()
        self.rect.x = 100
        self.rect.y = HEIGHT - self.rect.height - 50
        self.hitbox = pygame.Rect(self.rect.x, self.rect.y, self.rect.width - 20, self.rect.height - 15)
        self.speed = 5
        self.vel_y = 0
        self.jumping = False
        self.score = 0
        self.moving = False
        self.facing_right = True

    def update(self, platforms):
        keys = pygame.key.get_pressed()
        dx = 0
        dy = self.vel_y
        self.moving = False

        if keys[pygame.K_LEFT]:
            dx = -self.speed
            self.moving = True
            self.facing_right = False
        if keys[pygame.K_RIGHT]:
            dx = self.speed
            self.moving = True
            self.facing_right = True
        if keys[pygame.K_SPACE] and not self.jumping:
            self.vel_y = -15
            self.jumping = True
            if jump_sound:  #só toca se carregou certo
                jump_sound.play()

        self.vel_y += GRAVITY
        dy = self.vel_y

        # Movimento horizontal com colisão
        self.hitbox.x += dx
        for plat in platforms:
            if self.hitbox.colliderect(plat.rect):
                if dx > 0:
                    self.hitbox.right = plat.rect.left
                if dx < 0:
                    self.hitbox.left = plat.rect.right

        # Movimento vertical com colisão
        self.hitbox.y += dy
        for plat in platforms:
            if self.hitbox.colliderect(plat.rect):
                if dy > 0:
                    self.hitbox.bottom = plat.rect.top
                    self.vel_y = 0
                    self.jumping = False
                if dy < 0:
                    self.hitbox.top = plat.rect.bottom
                    self.vel_y = 0

        # Wrap nas laterais
        if self.hitbox.right < 0:
            self.hitbox.left = WIDTH
        elif self.hitbox.left > WIDTH:
            self.hitbox.right = 0

        # Alinha sprite à hitbox
        self.rect.midbottom = self.hitbox.midbottom
        self.rect.y += 8

        # Animação simples
        if self.moving:
            self.index += 0.2
            if self.index >= len(self.frames):
                self.index = 1
            if self.facing_right:
                self.image = self.frames[int(self.index)]
            else:
                self.image = self.frames_left[int(self.index)]
        else:
            self.image = player_idle if self.facing_right else player_idle_left


# Platform, Coin e lógica de geração continuam iguais
class Platform(pygame.sprite.Sprite):
    def __init__(self, x, y, w=120, h=20, color=None, moving=False):
        super().__init__()
        self.image = pygame.Surface((w, h))
        self.color = color if color else (34, 139, 34)
        self.image.fill(self.color)
        self.rect = self.image.get_rect()
        self.rect.x = x
        self.rect.y = y
        self.start_x = x
        self.moving = moving
        self.direction = 1
        self.speed = 1

    def update(self):
        if self.moving:
            self.rect.x += self.direction * self.speed
            if self.rect.x < 20 or self.rect.x + self.rect.width > WIDTH - 20:
                self.direction *= -1

class Coin(pygame.sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        self.image = pygame.Surface((25, 25), pygame.SRCALPHA)
        pygame.draw.circle(self.image, (255, 215, 0), (12, 12), 12)
        self.rect = self.image.get_rect()
        self.rect.x = x
        self.rect.y = y
        self.hitbox = pygame.Rect(self.rect.x + 5, self.rect.y + 5, self.rect.width - 10, self.rect.height - 10)

    def update(self):
        self.hitbox.topleft = self.rect.topleft

# GERAÇÃO DE PLATAFORMAS
def gerar_plataforma(prev_y, prev_x=None, min_gap=90, max_gap=160, min_width=80, max_width=150):
    new_y = prev_y - random.randint(min_gap, max_gap)
    w = random.randint(min_width, max_width)

    if prev_x is None:
        x = random.randint(50, WIDTH - w - 50)
    else:
        shift_range = WIDTH // 2
        x_shift = random.randint(-shift_range, shift_range)
        x = prev_x + x_shift
        x = max(20, min(x, WIDTH - w - 20))

    color = random.choice([(34,139,34), (60,179,113), (0,128,0)])
    moving = random.random() < 0.2
    plat = Platform(x, new_y, w, 20, color=color, moving=moving)
    coin = Coin(plat.rect.centerx - 12, plat.rect.y - 30) if random.random() < 0.5 else None
    return plat, coin, x

# ANIMAÇÃO MOEDAS
coin_font = pygame.font.SysFont("Arial", 60)
coin_anim_timer = 0
coin_anim_duration = 15
collected_coins = []

class AnimatedCoin:
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.timer = 30
        self.alpha = 255
        self.scale = 1.0

    def update(self):
        self.y -= 2
        self.alpha -= 8
        self.timer -= 1
        self.scale = 1.0 + 0.2 * math.sin(pygame.time.get_ticks() * 0.01)

    def draw(self, surface):
        size = int(25 * self.scale)
        surf = pygame.Surface((size, size), pygame.SRCALPHA)
        pygame.draw.circle(surf, (255, 215, 0, self.alpha), (size//2, size//2), size//2)
        pygame.draw.circle(surf, (200, 180, 0, self.alpha), (size//2, size//2), size//2, 2)
        surface.blit(surf, (self.x, self.y))

def draw_coins(count):
    global coin_anim_timer
    scale = 1.0 + 0.3 * (coin_anim_timer / coin_anim_duration)
    text = coin_font.render(f"{count}", True, (255, 215, 0))
    text_rect = text.get_rect(topleft=(80, 20))
    if coin_anim_timer > 0:
        text = pygame.transform.scale(text, (int(text_rect.width * scale), int(text_rect.height * scale)))
        coin_anim_timer -= 1
    shadow = coin_font.render(f"{count}", True, (0, 0, 0))
    screen.blit(shadow, (80+2, 20+2))
    screen.blit(text, (80, 20))
    pygame.draw.circle(screen, (255, 223, 0), (50, 50), 20)
    pygame.draw.circle(screen, (200, 180, 0), (50, 50), 20, 3)

def collect_coin():
    global coin_anim_timer
    player.score += 1
    coin_anim_timer = coin_anim_duration

# GAME OVER
def draw_game_over():
    global game_over_alpha, game_over_timer
    if game_over_alpha < 255:
        game_over_alpha += fade_speed
    game_over_timer += 1

    fade_surf = pygame.Surface((WIDTH, HEIGHT))
    fade_surf.fill((0, 0, 0))
    fade_surf.set_alpha(game_over_alpha)
    screen.blit(fade_surf, (0, 0))

    pulse = 1 + 0.05 * math.sin(game_over_timer * 0.1)

    text_main = game_over_font.render("GAME OVER", True, (255, 0, 0))
    text_rect = text_main.get_rect(center=(WIDTH//2, HEIGHT//3))
    shadow = game_over_font.render("GAME OVER", True, (50, 0, 0))
    shadow_rect = shadow.get_rect(center=(WIDTH//2 + 5, HEIGHT//3 + 5))
    screen.blit(shadow, shadow_rect)
    text_main_scaled = pygame.transform.scale(text_main, (int(text_rect.width * pulse), int(text_rect.height * pulse)))
    scaled_rect = text_main_scaled.get_rect(center=(WIDTH//2, HEIGHT//3))
    screen.blit(text_main_scaled, scaled_rect)

    text_sub = game_over_sub_font.render("Pressione R para Reiniciar", True, (255, 255, 0))
    text_sub_rect = text_sub.get_rect(center=(WIDTH//2, HEIGHT//2))
    screen.blit(text_sub, text_sub_rect)

    score_text = game_over_sub_font.render(f"Pontuação: {player.score}", True, (255, 255, 255))
    score_rect = score_text.get_rect(center=(WIDTH//2, HEIGHT//2 + 60))
    screen.blit(score_text, score_rect)

# RESET JOGO
world_height_px = 0  # altura global em pixels percorridos (camera scroll)

def reset_game():
    global player, player_group, platforms, coin_group, scroll_y, game_over, collected_coins, game_over_alpha, game_over_timer, world_height_px
    player = Player()
    player_group = pygame.sprite.Group(player)
    platforms = pygame.sprite.Group()
    coin_group = pygame.sprite.Group()
    collected_coins = []

    base = Platform(0, HEIGHT - 30, WIDTH, 30)
    platforms.add(base)

    prev_x = None
    prev_y = HEIGHT - 100
    for i in range(6):
        plat, coin, prev_x = gerar_plataforma(prev_y, prev_x)
        prev_y = plat.rect.y
        platforms.add(plat)
        if coin:
            coin_group.add(coin)

    scroll_y = 0
    game_over = False
    game_over_alpha = 0
    game_over_timer = 0
    world_height_px = 0  # zera a altura global a cada reset

reset_game()

# LOOP PRINCIPAL
running = True
while running:
    clock.tick(FPS)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()

    if not game_over:
        player.update(platforms)
        coin_group.update()
        platforms.update()

        # Camera segue o jogador: quando ele passa da metade da tela, desloca o mundo
        if player.hitbox.top <= HEIGHT // 2:
            scroll_y = HEIGHT // 2 - player.hitbox.top
            if scroll_y > 0:
                world_height_px += scroll_y  #acumula altura percorrida global
            player.hitbox.y += scroll_y
            for plat in platforms:
                plat.rect.y += scroll_y
            for coin in coin_group:
                coin.rect.y += scroll_y

        # Remoção de objetos fora da tela
        for plat in list(platforms):
            if plat.rect.top > HEIGHT:
                platforms.remove(plat)
        for coin in list(coin_group):
            if coin.rect.top > HEIGHT:
                coin_group.remove(coin)

        # Geração de novas plataformas
        while len(platforms) < 7:
            highest_y = min([p.rect.y for p in platforms])
            highest_x = max([p.rect.x for p in platforms if p.rect.y == highest_y], default=None)
            plat, coin, prev_x = gerar_plataforma(highest_y, highest_x)
            platforms.add(plat)
            if coin:
                coin_group.add(coin)

        # Coleta de moedas
        coins_hit = [coin for coin in coin_group if player.hitbox.colliderect(coin.hitbox)]
        for coin in coins_hit:
            coin_group.remove(coin)
            collect_coin()
            collected_coins.append(AnimatedCoin(coin.rect.x, coin.rect.y))
            if coin_sound:  # toca som se carregou corretamente
                coin_sound.play()

        # Game over se cair
        if player.hitbox.top > HEIGHT:
            game_over = True

    # Altitude em metros (derivada do scroll acumulado)
    altitude_m = world_height_px // PX_PER_M

    # Desenho de fundo baseado na altitude em METROS
    draw_background(screen, altitude_m)

    # Mundo
    platforms.draw(screen)
    coin_group.draw(screen)
    screen.blit(player.image, player.rect)

    # Animações de moedas
    for coin in collected_coins[:]:
        coin.update()
        coin.draw(screen)
        if coin.timer <= 0:
            collected_coins.remove(coin)

    # HUD e Game Over
    if not game_over:
        draw_coins(player.score)
        draw_hud(screen, altitude_m)
    else:
        draw_game_over()

    pygame.display.flip()

    if game_over and keys[pygame.K_r]:
        reset_game()
    if keys[pygame.K_ESCAPE]:
        running = False

pygame.quit()
sys.exit()

