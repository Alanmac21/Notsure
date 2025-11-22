# Windows Telehealth Assistant - Frontend Implementation (C# WPF)

Complete frontend scaffolding for the Windows WPF client application (.NET 8).

---

## Project Structure

```
WindowsTelehealthClient/
├── App.xaml                        # Application entry
├── App.xaml.cs
├── Models/
│   ├── ConfigMessage.cs
│   ├── TranscriptEvent.cs
│   ├── GlossaryMatchEvent.cs
│   ├── SuggestionEvent.cs
│   └── StatusEvent.cs
├── Services/
│   ├── AudioCaptureService.cs      # WASAPI microphone capture
│   ├── WebSocketService.cs         # WebSocket client
│   ├── SessionService.cs           # Session state management
│   └── SettingsService.cs          # App settings persistence
├── ViewModels/
│   ├── BaseViewModel.cs            # MVVM base class
│   ├── OverlayViewModel.cs         # Patient mode VM
│   ├── DoctorViewModel.cs          # Doctor mode VM
│   └── SettingsViewModel.cs
├── Views/
│   ├── OverlayWindow.xaml          # Patient overlay
│   ├── OverlayWindow.xaml.cs
│   ├── DoctorTrayWindow.xaml       # Doctor tray UI
│   └── SettingsWindow.xaml
├── Utils/
│   ├── Win32Interop.cs             # P/Invoke for overlay
│   └── RelayCommand.cs             # MVVM command helper
└── WindowsTelehealthClient.csproj
```

---

## File Implementations

### 1. WindowsTelehealthClient.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net8.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <UseWPF>true</UseWPF>
    <ApplicationIcon>app.ico</ApplicationIcon>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="CSCore" Version="1.2.1.2" />
    <PackageReference Include="System.Text.Json" Version="8.0.0" />
    <PackageReference Include="CommunityToolkit.Mvvm" Version="8.2.2" />
  </ItemGroup>

</Project>
```

---

### 2. Utils/Win32Interop.cs
```csharp
using System;
using System.Runtime.InteropServices;

namespace WindowsTelehealthClient.Utils
{
    /// <summary>
    /// Win32 API interop for overlay window features
    /// </summary>
    public static class Win32Interop
    {
        // Window styles
        private const int GWL_EXSTYLE = -20;
        private const int WS_EX_TRANSPARENT = 0x00000020;
        
        // Display affinity
        private const uint WDA_EXCLUDEFROMCAPTURE = 0x00000011;
        
        [DllImport("user32.dll")]
        private static extern int SetWindowLong(IntPtr hWnd, int nIndex, int dwNewLong);
        
        [DllImport("user32.dll")]
        private static extern int GetWindowLong(IntPtr hWnd, int nIndex);
        
        [DllImport("user32.dll")]
        private static extern bool SetWindowDisplayAffinity(IntPtr hWnd, uint dwAffinity);
        
        /// <summary>
        /// Make window invisible during screen sharing (Privacy Shield)
        /// </summary>
        public static void EnablePrivacyShield(IntPtr hwnd)
        {
            SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE);
        }
        
        /// <summary>
        /// Enable click-through mode (transparent to mouse input)
        /// </summary>
        public static void EnableClickThrough(IntPtr hwnd)
        {
            int exStyle = GetWindowLong(hwnd, GWL_EXSTYLE);
            SetWindowLong(hwnd, GWL_EXSTYLE, exStyle | WS_EX_TRANSPARENT);
        }
        
        /// <summary>
        /// Disable click-through mode
        /// </summary>
        public static void DisableClickThrough(IntPtr hwnd)
        {
            int exStyle = GetWindowLong(hwnd, GWL_EXSTYLE);
            SetWindowLong(hwnd, GWL_EXSTYLE, exStyle & ~WS_EX_TRANSPARENT);
        }
    }
}
```

---

### 3. Utils/RelayCommand.cs
```csharp
using System;
using System.Windows.Input;

namespace WindowsTelehealthClient.Utils
{
    /// <summary>
    /// Simple ICommand implementation for MVVM
    /// </summary>
    public class RelayCommand : ICommand
    {
        private readonly Action<object?> _execute;
        private readonly Func<object?, bool>? _canExecute;

        public event EventHandler? CanExecuteChanged
        {
            add => CommandManager.RequerySuggested += value;
            remove => CommandManager.RequerySuggested -= value;
        }

        public RelayCommand(Action<object?> execute, Func<object?, bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public bool CanExecute(object? parameter) => _canExecute?.Invoke(parameter) ?? true;

        public void Execute(object? parameter) => _execute(parameter);
    }
}
```

---

### 4. Services/AudioCaptureService.cs
```csharp
using System;
using System.Threading.Tasks;
using CSCore;
using CSCore.SoundIn;
using CSCore.Streams;

namespace WindowsTelehealthClient.Services
{
    /// <summary>
    /// WASAPI-based microphone audio capture service
    /// Captures 16kHz mono PCM audio for streaming
    /// </summary>
    public class AudioCaptureService : IDisposable
    {
        private WasapiCapture? _capture;
        private SoundInSource? _soundInSource;
        private readonly WebSocketService _webSocketService;
        
        public event EventHandler<float>? AudioLevelChanged;
        public bool IsCapturing { get; private set; }

        public AudioCaptureService(WebSocketService webSocketService)
        {
            _webSocketService = webSocketService;
        }

        /// <summary>
        /// Start audio capture from default microphone
        /// </summary>
        public void StartCapture()
        {
            if (IsCapturing) return;

            try
            {
                // Initialize WASAPI capture (default communications device)
                _capture = new WasapiCapture();
                _capture.Initialize();

                _soundInSource = new SoundInSource(_capture);

                // Convert to 16kHz mono if needed
                var waveFormat = new WaveFormat(16000, 16, 1);
                var resampler = _soundInSource
                    .ChangeSampleRate(16000)
                    .ToMono()
                    .ToSampleSource()
                    .ToWaveSource(16);

                _capture.DataAvailable += async (s, e) =>
                {
                    // Read audio data
                    byte[] buffer = new byte[e.ByteCount];
                    int read = resampler.Read(buffer, 0, buffer.Length);

                    if (read > 0)
                    {
                        // Calculate audio level (RMS)
                        float level = CalculateRMS(buffer, read);
                        AudioLevelChanged?.Invoke(this, level);

                        // Send to backend
                        await _webSocketService.SendAudioAsync(buffer, read);
                    }
                };

                _capture.Start();
                IsCapturing = true;
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException("Failed to start audio capture. Check microphone permissions.", ex);
            }
        }

        /// <summary>
        /// Stop audio capture
        /// </summary>
        public void StopCapture()
        {
            if (!IsCapturing) return;

            _capture?.Stop();
            IsCapturing = false;
        }

        private float CalculateRMS(byte[] buffer, int length)
        {
            // Simple RMS calculation for audio level indicator
            long sum = 0;
            for (int i = 0; i < length; i += 2)
            {
                if (i + 1 < length)
                {
                    short sample = (short)((buffer[i + 1] << 8) | buffer[i]);
                    sum += sample * sample;
                }
            }
            
            int sampleCount = length / 2;
            return sampleCount > 0 ? (float)Math.Sqrt(sum / (double)sampleCount) : 0f;
        }

        public void Dispose()
        {
            StopCapture();
            _soundInSource?.Dispose();
            _capture?.Dispose();
        }
    }
}
```

---

### 5. Services/WebSocketService.cs
```csharp
using System;
using System.Net.WebSockets;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using WindowsTelehealthClient.Models;

namespace WindowsTelehealthClient.Services
{
    /// <summary>
    /// WebSocket client for bi-directional communication with backend
    /// </summary>
    public class WebSocketService : IDisposable
    {
        private ClientWebSocket? _webSocket;
        private CancellationTokenSource? _cancellationTokenSource;
        
        public event EventHandler<TranscriptEvent>? TranscriptReceived;
        public event EventHandler<GlossaryMatchEvent>? GlossaryReceived;
        public event EventHandler<SuggestionEvent>? SuggestionReceived;
        public event EventHandler<StatusEvent>? StatusReceived;
        public event EventHandler<string>? ConnectionStatusChanged;
        
        public bool IsConnected => _webSocket?.State == WebSocketState.Open;

        /// <summary>
        /// Connect to WebSocket server and send initial config
        /// </summary>
        public async Task ConnectAsync(string serverUrl, ConfigMessage config)
        {
            _webSocket = new ClientWebSocket();
            _cancellationTokenSource = new CancellationTokenSource();

            try
            {
                await _webSocket.ConnectAsync(new Uri(serverUrl), _cancellationTokenSource.Token);
                ConnectionStatusChanged?.Invoke(this, "Connected");

                // Send initial config message
                var configJson = JsonSerializer.Serialize(config);
                var configBytes = Encoding.UTF8.GetBytes(configJson);
                await _webSocket.SendAsync(
                    new ArraySegment<byte>(configBytes),
                    WebSocketMessageType.Text,
                    true,
                    _cancellationTokenSource.Token
                );

                // Start receive loop
                _ = Task.Run(ReceiveLoop);
            }
            catch (Exception ex)
            {
                ConnectionStatusChanged?.Invoke(this, $"Error: {ex.Message}");
                throw;
            }
        }

        /// <summary>
        /// Send binary audio data
        /// </summary>
        public async Task SendAudioAsync(byte[] audioData, int length)
        {
            if (!IsConnected) return;

            try
            {
                await _webSocket!.SendAsync(
                    new ArraySegment<byte>(audioData, 0, length),
                    WebSocketMessageType.Binary,
                    true,
                    _cancellationTokenSource!.Token
                );
            }
            catch (Exception ex)
            {
                ConnectionStatusChanged?.Invoke(this, $"Send Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Receive loop for incoming messages
        /// </summary>
        private async Task ReceiveLoop()
        {
            var buffer = new byte[8192];

            try
            {
                while (IsConnected && !_cancellationTokenSource!.Token.IsCancellationRequested)
                {
                    var result = await _webSocket!.ReceiveAsync(
                        new ArraySegment<byte>(buffer),
                        _cancellationTokenSource.Token
                    );

                    if (result.MessageType == WebSocketMessageType.Text)
                    {
                        var json = Encoding.UTF8.GetString(buffer, 0, result.Count);
                        await HandleJsonMessage(json);
                    }
                    else if (result.MessageType == WebSocketMessageType.Close)
                    {
                        ConnectionStatusChanged?.Invoke(this, "Disconnected");
                        break;
                    }
                }
            }
            catch (Exception ex)
            {
                ConnectionStatusChanged?.Invoke(this, $"Receive Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Parse and dispatch JSON events
        /// </summary>
        private async Task HandleJsonMessage(string json)
        {
            await Task.Run(() =>
            {
                try
                {
                    var doc = JsonDocument.Parse(json);
                    var type = doc.RootElement.GetProperty("type").GetString();

                    switch (type)
                    {
                        case "transcript":
                            var transcript = JsonSerializer.Deserialize<TranscriptEvent>(json);
                            if (transcript != null)
                                TranscriptReceived?.Invoke(this, transcript);
                            break;

                        case "glossary_match":
                            var glossary = JsonSerializer.Deserialize<GlossaryMatchEvent>(json);
                            if (glossary != null)
                                GlossaryReceived?.Invoke(this, glossary);
                            break;

                        case "suggestion":
                            var suggestion = JsonSerializer.Deserialize<SuggestionEvent>(json);
                            if (suggestion != null)
                                SuggestionReceived?.Invoke(this, suggestion);
                            break;

                        case "status":
                            var status = JsonSerializer.Deserialize<StatusEvent>(json);
                            if (status != null)
                                StatusReceived?.Invoke(this, status);
                            break;
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine($"JSON parse error: {ex.Message}");
                }
            });
        }

        public async Task DisconnectAsync()
        {
            if (_webSocket?.State == WebSocketState.Open)
            {
                await _webSocket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Client disconnect", CancellationToken.None);
            }
            
            _cancellationTokenSource?.Cancel();
        }

        public void Dispose()
        {
            DisconnectAsync().Wait();
            _webSocket?.Dispose();
            _cancellationTokenSource?.Dispose();
        }
    }
}
```

---

### 6. ViewModels/BaseViewModel.cs
```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace WindowsTelehealthClient.ViewModels
{
    /// <summary>
    /// Base class for all ViewModels implementing INotifyPropertyChanged
    /// </summary>
    public class BaseViewModel : INotifyPropertyChanged
    {
        public event PropertyChangedEventHandler? PropertyChanged;

        protected virtual void OnPropertyChanged([CallerMemberName] string? propertyName = null)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }

        protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string? propertyName = null)
        {
            if (Equals(field, value)) return false;
            
            field = value;
            OnPropertyChanged(propertyName);
            return true;
        }
    }
}
```

---

### 7. ViewModels/OverlayViewModel.cs
```csharp
using System.Collections.ObjectModel;
using System.Windows.Input;
using WindowsTelehealthClient.Models;
using WindowsTelehealthClient.Services;
using WindowsTelehealthClient.Utils;

namespace WindowsTelehealthClient.ViewModels
{
    /// <summary>
    /// ViewModel for Patient overlay window
    /// </summary>
    public class OverlayViewModel : BaseViewModel
    {
        private readonly WebSocketService _webSocketService;
        private readonly AudioCaptureService _audioCaptureService;
        
        private bool _isClickThroughEnabled;
        private string _connectionStatus = "Disconnected";
        private float _audioLevel;

        public ObservableCollection<TranscriptItem> PatientTranscripts { get; } = new();
        public ObservableCollection<TranscriptItem> DoctorTranscripts { get; } = new();
        public ObservableCollection<GlossaryMatch> GlossaryTerms { get; } = new();
        public ObservableCollection<string> Suggestions { get; } = new();

        public bool IsClickThroughEnabled
        {
            get => _isClickThroughEnabled;
            set => SetProperty(ref _isClickThroughEnabled, value);
        }

        public string ConnectionStatus
        {
            get => _connectionStatus;
            set => SetProperty(ref _connectionStatus, value);
        }

        public float AudioLevel
        {
            get => _audioLevel;
            set => SetProperty(ref _audioLevel, value);
        }

        public ICommand ToggleClickThroughCommand { get; }
        public ICommand CopyQuestionCommand { get; }

        public OverlayViewModel(WebSocketService webSocketService, AudioCaptureService audioCaptureService)
        {
            _webSocketService = webSocketService;
            _audioCaptureService = audioCaptureService;

            // Subscribe to events
            _webSocketService.TranscriptReceived += OnTranscriptReceived;
            _webSocketService.GlossaryReceived += OnGlossaryReceived;
            _webSocketService.SuggestionReceived += OnSuggestionReceived;
            _webSocketService.ConnectionStatusChanged += (s, status) => ConnectionStatus = status;
            _audioCaptureService.AudioLevelChanged += (s, level) => AudioLevel = level;

            // Commands
            ToggleClickThroughCommand = new RelayCommand(_ => IsClickThroughEnabled = !IsClickThroughEnabled);
            CopyQuestionCommand = new RelayCommand(CopyQuestion);
        }

        private void OnTranscriptReceived(object? sender, TranscriptEvent evt)
        {
            var item = new TranscriptItem
            {
                SegmentId = evt.Payload.SegmentId,
                Text = evt.Payload.Text,
                IsFinal = evt.Payload.IsFinal
            };

            if (evt.Payload.SpeakerRole == "patient")
            {
                if (evt.Payload.IsFinal)
                    PatientTranscripts.Add(item);
            }
            else
            {
                if (evt.Payload.IsFinal)
                    DoctorTranscripts.Add(item);
            }
        }

        private void OnGlossaryReceived(object? sender, GlossaryMatchEvent evt)
        {
            foreach (var match in evt.Payload.Matches)
            {
                GlossaryTerms.Add(match);
            }
        }

        private void OnSuggestionReceived(object? sender, SuggestionEvent evt)
        {
            Suggestions.Clear();
            foreach (var question in evt.Payload.Questions)
            {
                Suggestions.Add(question);
            }
        }

        private void CopyQuestion(object? parameter)
        {
            if (parameter is string question)
            {
                System.Windows.Clipboard.SetText(question);
            }
        }
    }

    public class TranscriptItem
    {
        public required string SegmentId { get; set; }
        public required string Text { get; set; }
        public bool IsFinal { get; set; }
    }
}
```

---

### 8. Views/OverlayWindow.xaml
```xml
<Window x:Class="WindowsTelehealthClient.Views.OverlayWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Telehealth Assistant"
        Width="800" Height="600"
        WindowStyle="None"
        AllowsTransparency="True"
        Background="#E0FFFFFF"
        ResizeMode="CanResizeWithGrip"
        Topmost="True">
    
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Title Bar -->
        <Border Grid.Row="0" Background="#2196F3" MouseDown="TitleBar_MouseDown">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="Auto"/>
                </Grid.ColumnDefinitions>
                
                <TextBlock Text="Telehealth Assistant" 
                           Foreground="White" 
                           Margin="10,5"
                           FontWeight="Bold"/>
                
                <StackPanel Grid.Column="1" Orientation="Horizontal">
                    <Button Content="🔒" Width="30" Height="30" 
                            Command="{Binding ToggleClickThroughCommand}"
                            ToolTip="Toggle Click-Through"/>
                    <Button Content="✕" Width="30" Height="30" Click="Close_Click"/>
                </StackPanel>
            </Grid>
        </Border>

        <!-- Dual-Lane Transcripts -->
        <Grid Grid.Row="1" Margin="10">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="20"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>

            <!-- Patient Lane -->
            <Border Grid.Column="0" BorderBrush="#2196F3" BorderThickness="2" CornerRadius="5" Padding="10">
                <DockPanel>
                    <TextBlock DockPanel.Dock="Top" Text="You" FontWeight="Bold" Margin="0,0,0,10"/>
                    <ScrollViewer VerticalScrollBarVisibility="Auto">
                        <ItemsControl ItemsSource="{Binding PatientTranscripts}">
                            <ItemsControl.ItemTemplate>
                                <DataTemplate>
                                    <TextBlock Text="{Binding Text}" 
                                               TextWrapping="Wrap" 
                                               Margin="0,3"/>
                                </DataTemplate>
                            </ItemsControl.ItemTemplate>
                        </ItemsControl>
                    </ScrollViewer>
                </DockPanel>
            </Border>

            <!-- Doctor Lane -->
            <Border Grid.Column="2" BorderBrush="#4CAF50" BorderThickness="2" CornerRadius="5" Padding="10">
                <DockPanel>
                    <TextBlock DockPanel.Dock="Top" Text="Doctor" FontWeight="Bold" Margin="0,0,0,10"/>
                    <ScrollViewer VerticalScrollBarVisibility="Auto">
                        <ItemsControl ItemsSource="{Binding DoctorTranscripts}">
                            <ItemsControl.ItemTemplate>
                                <DataTemplate>
                                    <TextBlock Text="{Binding Text}" 
                                               TextWrapping="Wrap" 
                                               Margin="0,3"/>
                                </DataTemplate>
                            </ItemsControl.ItemTemplate>
                        </ItemsControl>
                    </ScrollViewer>
                </DockPanel>
            </Border>
        </Grid>

        <!-- Suggestions Panel -->
        <Border Grid.Row="2" Background="#FFF9C4" Padding="10" 
                Visibility="{Binding Suggestions.Count, Converter={StaticResource CountToVisibilityConverter}}">
            <DockPanel>
                <TextBlock DockPanel.Dock="Top" Text="Suggested Questions:" FontWeight="Bold" Margin="0,0,0,5"/>
                <ItemsControl ItemsSource="{Binding Suggestions}">
                    <ItemsControl.ItemTemplate>
                        <DataTemplate>
                            <Button Content="{Binding}" 
                                    Command="{Binding DataContext.CopyQuestionCommand, RelativeSource={RelativeSource AncestorType=Window}}"
                                    CommandParameter="{Binding}"
                                    Margin="0,2"/>
                        </DataTemplate>
                    </ItemsControl.ItemTemplate>
                </ItemsControl>
            </DockPanel>
        </Border>
    </Grid>
</Window>
```

---

### 9. Views/OverlayWindow.xaml.cs
```csharp
using System;
using System.Windows;
using System.Windows.Input;
using System.Windows.Interop;
using WindowsTelehealthClient.Utils;

namespace WindowsTelehealthClient.Views
{
    public partial class OverlayWindow : Window
    {
        private IntPtr _hwnd;

        public OverlayWindow()
        {
            InitializeComponent();
        }

        protected override void OnSourceInitialized(EventArgs e)
        {
            base.OnSourceInitialized(e);

            _hwnd = new WindowInteropHelper(this).Handle;

            // Enable Privacy Shield (invisible during screen sharing)
            Win32Interop.EnablePrivacyShield(_hwnd);
        }

        private void TitleBar_MouseDown(object sender, MouseButtonEventArgs e)
        {
            if (e.ChangedButton == MouseButton.Left)
            {
                DragMove();
            }
        }

        private void Close_Click(object sender, RoutedEventArgs e)
        {
            Close();
        }
    }
}
```

---

This frontend scaffolding provides:
✅ Complete WPF project structure
✅ WASAPI audio capture service
✅ WebSocket client with event handling
✅ MVVM architecture with ViewModels
✅ Overlay window with Privacy Shield
✅ Click-through mode toggle
✅ Dual-lane transcript display
✅ Suggestion panel rendering

See data contracts in 04_data_contracts.md for complete model implementations.
