import pygame
import time
import threading
from typing import Optional

class PygameMusicPlayer:
    def __init__(self):
        pygame.mixer.init(frequency=44100, size=-16, channels=2)
        self._position_ms = 0  # 当前播放位置（毫秒）
        self._last_update = 0  # 最后更新时间戳（毫秒）
        self._paused_at = 0    # 暂停时的位置
        self._is_playing = False
        self._lock = threading.Lock()
        self._tracker_thread: Optional[threading.Thread] = None

    def play(self, file_path: str) -> bool:
        """加载并播放音乐，返回是否成功"""
        try:
            pygame.mixer.music.load(file_path)
            pygame.mixer.music.play()
            with self._lock:
                self._position_ms = 0
                self._last_update = time.time() * 1000
                self._is_playing = True
            self._start_position_tracker()
            return True
        except pygame.error as e:
            print(f"播放失败: {e}")
            return False

    def _start_position_tracker(self):
        """启动独立线程跟踪播放进度"""
        def tracker():
            while True:
                with self._lock:
                    if not self._is_playing:
                        break
                    now = time.time() * 1000
                    self._position_ms += now - self._last_update
                    self._last_update = now
                time.sleep(0.016)  # ~60Hz更新频率

        if self._tracker_thread and self._tracker_thread.is_alive():
            return

        self._tracker_thread = threading.Thread(
            target=tracker, 
            daemon=True
        )
        self._tracker_thread.start()

    def set_position(self, position_ms: int):
        """跳转到精确位置（毫秒）"""
        with self._lock:
            pygame.mixer.music.set_pos(position_ms / 1000)
            self._position_ms = position_ms
            self._last_update = time.time() * 1000

    def get_position(self) -> int:
        """获取当前精确位置（毫秒）"""
        with self._lock:
            if self._is_playing:
                now = time.time() * 1000
                self._position_ms += now - self._last_update
                self._last_update = now
            return int(self._position_ms)

    def pause(self):
        """暂停音乐"""
        with self._lock:
            if self._is_playing:
                pygame.mixer.music.pause()
                self._paused_at = self._position_ms
                self._is_playing = False

    def unpause(self):
        """恢复播放"""
        with self._lock:
            if not self._is_playing:
                pygame.mixer.music.unpause()
                self._position_ms = self._paused_at
                self._last_update = time.time() * 1000
                self._is_playing = True
                self._start_position_tracker()

    def stop(self):
        """停止并释放资源"""
        with self._lock:
            pygame.mixer.music.stop()
            self._is_playing = False

# 使用示例
if __name__ == "__main__":
    player = PygameMusicPlayer()
    if player.play("test.mp3"):  # 替换为你的文件
        print("播放开始，按Ctrl+C停止")
        
        # 测试跳转功能
        time.sleep(2)
        player.set_position(30000)  # 跳转到30秒
        
        try:
            while True:
                pos = player.get_position()
                mins, secs = divmod(pos // 1000, 60)
                print(f"\r当前进度: {mins:02d}:{secs:02d}.{pos%1000:03d}", end="")
                time.sleep(0.1)
        except KeyboardInterrupt:
            player.stop()
            print("\n播放已停止")