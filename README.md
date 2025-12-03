# My-python-
import pygame

# 1. Initialize Pygame
pygame.init()

# 2. Set up the display window
window_width = 800
window_height = 600
screen = pygame.display.set_mode((window_width, window_height))
pygame.display.set_caption("My First Game")

# Define colors (R, G, B)
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
BLUE = (0, 0, 255)

# 3. Game loop
running = True
while running:
    # 4. Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # 5. Game logic (e.g., move player, check collisions) goes here

    # 6. Drawing
    screen.fill(BLUE) # Fill the screen with blue

    # Draw a white rectangle (player example)
    pygame.draw.rect(screen, WHITE, (window_width // 2, window_height // 2, 50, 50))

    # 7. Update the display
    pygame.display.update()

# 8. Quit Pygame
pygame.quit()
