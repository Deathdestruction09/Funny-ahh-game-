#this is solely for entertainment purpose dont misuse it :)

import pygame
import sys
import random
from pygame.math import Vector2

pygame.init()
pygame.mixer.init()
print("mixer init:", pygame.mixer.get_init())

# Window
WIDTH, HEIGHT = 800, 600
FPS = 60

# Physics & pipes (made easier)
GRAVITY = 0.45
BIRD_JUMP = -10
PIPE_SPEED = 3
PIPE_GAP = 230          # bigger gap
PIPE_WIDTH = 110        # wider pipes

# ---------- LOAD ASSETS ----------

# Modi bird image
try:
    MODI_IMG = pygame.image.load("modi_hd.png")
    MODI_IMG = pygame.transform.scale(MODI_IMG, (80, 80))
except Exception as e:
    print("Error loading modi_hd.png:", e)
    MODI_IMG = None

# Rahul pipe image
try:
    RAHUL_IMG = pygame.image.load("rahul_gandhi.png")
except Exception as e:
    print("Error loading rahul_gandhi.png:", e)
    RAHUL_IMG = None

# Rajya Sabha background image
try:
    SABHA_BG = pygame.image.load("rajya_sabha.png")
    SABHA_BG = pygame.transform.scale(SABHA_BG, (WIDTH, HEIGHT))
except Exception as e:
    print("Error loading rajya_sabha.png:", e)
    SABHA_BG = None

# Game‑over “sorry sorry” sound  (short wav/ogg strongly recommended)
try:
    GAMEOVER_SOUND = pygame.mixer.Sound("sorry_sorry.wav")
    print("loaded sorry_sorry.wav")
except Exception as e:
    print("error loading sorry sound:", e)
    GAMEOVER_SOUND = None

# Looping “wah modiji wah” music
WAH_MUSIC = "Wah modiji wah meme template.mp3"   # exact filename


# ---------- GAME OBJECTS ----------

class ModiBird:
    def __init__(self):
        self.pos = Vector2(WIDTH // 4, HEIGHT // 2)
        self.vel = Vector2(0, 0)
        self.size = 40
        self.rect = pygame.Rect(0, 0, self.size * 2, self.size * 2)
        self.rotation = 0
        self.started = False
    
    def update(self):
        self.vel.y += GRAVITY
        self.pos += self.vel
        self.rect.center = self.pos
        self.rotation = max(-20, min(25, -self.vel.y * 3))
    
    def jump(self):
        self.vel.y = BIRD_JUMP
        self.started = True
    
    def draw(self, screen):
        if MODI_IMG:
            rotated = pygame.transform.rotate(MODI_IMG, self.rotation)
            rect = rotated.get_rect(center=self.pos)
            screen.blit(rotated, rect)
        else:
            pygame.draw.circle(
                screen, (255, 215, 0),
                (int(self.pos.x), int(self.pos.y)), self.size
            )
    
    def offscreen(self):
        return self.pos.y > HEIGHT + 50 or self.pos.y < -50


class RahulPipe:
    def __init__(self, x):
        self.x = x
        self.height = random.randint(80, HEIGHT - PIPE_GAP - 80)
        self.passed = False
        self.top_rect = pygame.Rect(self.x, 0, PIPE_WIDTH, self.height)
        self.bottom_rect = pygame.Rect(
            self.x, self.height + PIPE_GAP,
            PIPE_WIDTH, HEIGHT - self.height - PIPE_GAP
        )
    
    def update(self):
        self.x -= PIPE_SPEED
        self.top_rect.x = self.x
        self.bottom_rect.x = self.x
    
    def draw(self, screen):
        if RAHUL_IMG:
            # top
            top_img = pygame.transform.scale(
                RAHUL_IMG, (PIPE_WIDTH, self.height)
            )
            screen.blit(top_img, (self.x, 0))
            # bottom
            bottom_h = HEIGHT - self.height - PIPE_GAP
            bottom_img = pygame.transform.scale(
                RAHUL_IMG, (PIPE_WIDTH, bottom_h)
            )
            screen.blit(bottom_img, (self.x, self.height + PIPE_GAP))
        else:
            pygame.draw.rect(screen, (0, 200, 0), self.top_rect)
            pygame.draw.rect(screen, (0, 170, 0), self.bottom_rect)
        pygame.draw.rect(screen, (0, 0, 0), self.top_rect, 2)
        pygame.draw.rect(screen, (0, 0, 0), self.bottom_rect, 2)
    
    def collides_with(self, bird):
        return self.top_rect.colliderect(bird.rect) or self.bottom_rect.colliderect(bird.rect)
    
    def offscreen(self):
        return self.x < -PIPE_WIDTH


# ---------- DRAW HELPERS ----------

def draw_sabha_bg(screen):
    if SABHA_BG:
        screen.blit(SABHA_BG, (0, 0))
    else:
        screen.fill((90, 140, 210))
        pygame.draw.rect(screen, (34, 139, 34), (0, HEIGHT - 60, WIDTH, 60))


def start_screen(screen, clock):
    font_big = pygame.font.Font(None, 70)
    font_small = pygame.font.Font(None, 36)
    waiting = True
    while waiting:
        clock.tick(FPS)
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if event.type == pygame.MOUSEBUTTONDOWN or \
               (event.type == pygame.KEYDOWN and event.key in (pygame.K_SPACE, pygame.K_RETURN)):
                waiting = False
        
        draw_sabha_bg(screen)
        title = font_big.render("Rajya Sabha Adalat", True, (255, 255, 255))
        prompt = font_small.render("Click to enter", True, (255, 255, 0))
        title_rect = title.get_rect(center=(WIDTH // 2, HEIGHT // 2 - 40))
        prompt_rect = prompt.get_rect(center=(WIDTH // 2, HEIGHT // 2 + 20))
        screen.blit(title, title_rect)
        screen.blit(prompt, prompt_rect)
        pygame.display.flip()


# ---------- MAIN GAME LOOP ----------

def main():
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption("Modi Flappy – Rajya Sabha Adalat")
    clock = pygame.time.Clock()
    
    start_screen(screen, clock)
    
    bird = ModiBird()
    pipes = []
    score = 0
    game_over = False
    pipe_timer = 0

    wah_started = False
    dead_once = False
    
    running = True
    while running:
        clock.tick(FPS)
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_SPACE, pygame.K_UP):
                    if game_over:
                        # restart
                        bird = ModiBird()
                        pipes = []
                        score = 0
                        game_over = False
                        pipe_timer = 0
                        wah_started = False
                        dead_once = False
                    else:
                        bird.jump()
                        # start “wah modiji wah” on first movement
                        if (not wah_started) and bird.started:
                            try:
                                pygame.mixer.music.load(WAH_MUSIC)
                                pygame.mixer.music.play(-1)  # loop forever [web:21][web:66]
                                print("started wah loop")
                                wah_started = True
                            except Exception as e:
                                print("error starting wah:", e)
        
        if not game_over:
            bird.update()
            pipe_timer += 1
            if pipe_timer > 90:
                pipes.append(RahulPipe(WIDTH + 60))
                pipe_timer = 0
            
            for pipe in pipes[:]:
                pipe.update()
                if pipe.offscreen():
                    pipes.remove(pipe)
                if not pipe.passed and pipe.x + PIPE_WIDTH < bird.pos.x:
                    pipe.passed = True
                    score += 1

            # death detection
            died_now = bird.offscreen() or any(p.collides_with(bird) for p in pipes)

            if died_now:
                if not dead_once:
                    dead_once = True
                    print("DEAD: playing sorry")
                    try:
                        pygame.mixer.music.stop()      # stop wah loop [web:21]
                    except Exception as e:
                        print("error stopping music:", e)
                    if GAMEOVER_SOUND:
                        GAMEOVER_SOUND.play()         # "sorry sorry" once [web:3][web:65]
                game_over = True
        
        # draw
        draw_sabha_bg(screen)
        for pipe in pipes:
            pipe.draw(screen)
        bird.draw(screen)
        
        font = pygame.font.Font(None, 64)
        score_text = font.render(str(score), True, (255, 255, 255))
        screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, 40))
        
        if game_over:
            over_font = pygame.font.Font(None, 42)
            msg = over_font.render("Game over - press SPACE to retry", True, (255, 255, 0))
            rect = msg.get_rect(center=(WIDTH // 2, HEIGHT // 2))
            screen.blit(msg, rect)
        
        pygame.display.flip()
    
    pygame.quit()
    sys.exit()


if __name__ == "__main__":
    main()
