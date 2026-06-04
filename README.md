# Ultra-runner
import pygame
import random
import sys

pygame.init()

WIDTH, HEIGHT = 450, 700
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Dir Surfer - Ft. Dir Police 👮‍♂️")
clock = pygame.time.Clock()
FPS = 60

# Colors
SKY = (135, 206, 235)
GROUND = (80, 60, 40)
LINE_COLOR = (255, 255, 255)
PLAYER_COLOR = (50, 150, 255)
TRAIN_COLOR = (200, 50, 50)
COIN_COLOR = (255, 215, 0)
PAHAR_COLOR = (90, 110, 70)
POLICE_COLOR = (0, 0, 150)
BARRIER_COLOR = (139, 69, 19)

LANE_WIDTH = WIDTH // 3
lanes = [LANE_WIDTH//2, WIDTH//2, WIDTH - LANE_WIDTH//2]  # 3 lanes kar di

class Player:
    def __init__(self):
        self.lane = 1
        self.width = 40
        self.height = 60
        self.x = lanes[self.lane] - self.width//2
        self.y = HEIGHT - 150
        self.jumping = False
        self.jump_vel = 0
        self.gravity = 1
        self.ground_y = HEIGHT - 150
        self.rolling = False
        self.roll_timer = 0
        self.has_magnet = False
        self.magnet_timer = 0

    def move_left(self):
        if self.lane > 0 and not self.jumping:
            self.lane -= 1

    def move_right(self):
        if self.lane < 2 and not self.jumping:  # 2 tak ja sakta hai ab
            self.lane += 1

    def jump(self):
        if not self.jumping and not self.rolling:
            self.jumping = True
            self.jump_vel = -18

    def roll(self):
        if not self.jumping and not self.rolling:
            self.rolling = True
            self.roll_timer = 30

    def update(self):
        target_x = lanes[self.lane] - self.width//2
        self.x += (target_x - self.x) * 0.3

        if self.jumping:
            self.y += self.jump_vel
            self.jump_vel += self.gravity
            if self.y >= self.ground_y:
                self.y = self.ground_y
                self.jumping = False
                self.jump_vel = 0

        if self.rolling:
            self.roll_timer -= 1
            if self.roll_timer <= 0:
                self.rolling = False

        if self.has_magnet:
            self.magnet_timer -= 1
            if self.magnet_timer <= 0:
                self.has_magnet = False

    def draw(self):
        h = self.height // 2 if self.rolling else self.height
        y_pos = self.y + self.height//2 if self.rolling else self.y
        pygame.draw.rect(screen, PLAYER_COLOR, (self.x, y_pos, self.width, h))
        pygame.draw.rect(screen, (255,255,255), (self.x+8, y_pos+10, 8, 8))
        if self.has_magnet:
            pygame.draw.circle(screen, (255,0,255), (int(self.x+self.width//2), int(y_pos-10)), 5)

class Police:
    def __init__(self):
        self.width = 45
        self.height = 65
        self.x = WIDTH//2 - self.width//2
        self.y = HEIGHT - 80

    def update(self, player_x):
        target_x = player_x - self.width//2
        self.x += (target_x - self.x) * 0.05

    def draw(self):
        pygame.draw.rect(screen, POLICE_COLOR, (self.x, self.y, self.width, self.height))
        pygame.draw.rect(screen, (255,215,0), (self.x+10, self.y-5, 25, 5))

class Train:
    def __init__(self, lane):
        self.lane = lane
        self.width = 80
        self.height = 70
        self.x = lanes[self.lane] - self.width//2  # FIXED
        self.y = -self.height
        self.speed = 8

    def update(self):
        self.y += self.speed

    def draw(self):
        pygame.draw.rect(screen, TRAIN_COLOR, (self.x, self.y, self.width, self.height))

class Barrier:
    def __init__(self, lane):
        self.lane = lane
        self.width = 80
        self.height = 30
        self.x = lanes[self.lane] - self.width//2  # FIXED
        self.y = -self.height
        self.speed = 8

    def update(self):
        self.y += self.speed

    def draw(self):
        pygame.draw.rect(screen, BARRIER_COLOR, (self.x, self.y, self.width, self.height))

class Coin:
    def __init__(self, lane, y=None):
        self.lane = lane
        self.size = 25
        self.x = lanes[self.lane] - self.size//2  # FIXED
        self.y = -self.size if y is None else y
        self.speed = 8

    def update(self):
        self.y += self.speed

    def draw(self):
        pygame.draw.circle(screen, COIN_COLOR, (self.x + self.size//2, self.y + self.size//2), self.size//2)

class PowerUp:
    def __init__(self, lane):
        self.lane = lane
        self.size = 30
        self.x = lanes[self.lane] - self.size//2  # FIXED
        self.y = -self.size
        self.speed = 8
        self.type = "magnet"

    def update(self):
        self.y += self.speed

    def draw(self):
        pygame.draw.rect(screen, (255,0,255), (self.x, self.y, self.size, self.size))
        pygame.draw.rect(screen, (255,255,255), (self.x+5, self.y+5, 20, 20))

def draw_pahar():
    pygame.draw.polygon(screen, PAHAR_COLOR, [(0,250), (80,120), (160,200), (250,90), (350,180), (450,130), (450,350), (0,350)])

# Game Objects
player = Player()
police = Police()
trains = []
barriers = []
coins = []
powerups = []

score = 0
game_speed = 8
