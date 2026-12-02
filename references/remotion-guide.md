# Remotion Scene Template (Estetika Kelir)

Use this React/TypeScript component in a Remotion project (`1920x1080` at `30fps` for horizontal compilations, or `1080x1920` at `30fps` for vertical Shorts) to render backlit shadow silhouettes, three-layer rack-focus blur, and dual-color narrator/dialogue captions.

```tsx
import React from 'react';
import {
  AbsoluteFill,
  interpolate,
  useCurrentFrame,
  useVideoConfig,
} from 'remotion';

export interface CaptionLine {
  type: 'narrator' | 'dialogue';
  speaker?: string;
  text: string;
  startFrame: number;
  endFrame: number;
  focusLayer: 'foreground' | 'midground' | 'background';
}

export interface KelirSceneProps {
  headerTag: string;
  captions: CaptionLine[];
}

export const KelirScene: React.FC<KelirSceneProps> = ({
  headerTag,
  captions,
}) => {
  const frame = useCurrentFrame();
  const { width, height } = useVideoConfig();

  const activeCaption = captions.find(
    (c) => frame >= c.startFrame && frame <= c.endFrame
  );
  const focusLayer = activeCaption?.focusLayer ?? 'midground';

  // Subtle breathing and lamp flicker animation
  const lampPulse = interpolate(Math.sin(frame * 0.08), [-1, 1], [0.94, 1.03]);
  const breathOffset = Math.sin(frame * 0.06) * 2.5;

  const getLayerBlur = (layer: 'foreground' | 'midground' | 'background') =>
    focusLayer === layer ? 'blur(0px)' : 'blur(4px)';

  return (
    <AbsoluteFill
      style={{
        backgroundColor: '#080402',
        fontFamily: 'Inter, system-ui, sans-serif',
        overflow: 'hidden',
      }}
    >
      {/* Warm Backlit Kelir Screen Gradient */}
      <div
        style={{
          position: 'absolute',
          inset: 0,
          background:
            'radial-gradient(circle at 50% 45%, #E89B48 0%, #C46D24 38%, #3B1D0A 74%, #080402 100%)',
          transform: `scale(${lampPulse})`,
        }}
      />

      {/* Background Layer (Trees, Empty House, Streetlamp) */}
      <div
        style={{
          position: 'absolute',
          inset: 0,
          filter: getLayerBlur('background'),
          transition: 'filter 0.4s ease',
        }}
      >
        <svg width={width} height={height} viewBox="0 0 1920 1080">
          <rect x="0" y="840" width="1920" height="240" fill="#0A0604" />
          <rect x="360" y="220" width="14" height="620" fill="#0A0604" />
          <path d="M360 220 Q430 190 480 230" stroke="#0A0604" strokeWidth="12" fill="none" />
          <circle cx="480" cy="242" r="95" fill="rgba(255, 224, 163, 0.25)" />
        </svg>
      </div>

      {/* Midground Layer (Main Jointed Silhouette Character) */}
      <div
        style={{
          position: 'absolute',
          inset: 0,
          filter: getLayerBlur('midground'),
          transition: 'filter 0.4s ease',
        }}
      >
        <svg width={width} height={height} viewBox="0 0 1920 1080">
          <g transform={`translate(920, ${520 + breathOffset})`}>
            <rect x="-24" y="55" width="48" height="145" rx="18" fill="#0A0604" />
            <circle cx="0" cy="25" r="26" fill="#0A0604" />
            <rect x="-20" y="195" width="16" height="130" rx="8" fill="#0A0604" />
            <rect x="6" y="195" width="16" height="130" rx="8" fill="#0A0604" />
          </g>
        </svg>
      </div>

      {/* Foreground Layer (Tall Grass & Mist Vignette) */}
      <div
        style={{
          position: 'absolute',
          inset: 0,
          pointerEvents: 'none',
          filter: getLayerBlur('foreground'),
          transition: 'filter 0.4s ease',
        }}
      >
        <div
          style={{
            position: 'absolute',
            bottom: 0,
            left: 0,
            right: 0,
            height: '18%',
            background:
              'linear-gradient(to top, rgba(8, 4, 2, 0.95) 0%, rgba(8, 4, 2, 0) 100%)',
          }}
        />
      </div>

      {/* Persistent Top Header */}
      <div
        style={{
          position: 'absolute',
          top: 38,
          left: 0,
          right: 0,
          textAlign: 'center',
          color: '#F5DEC4',
          opacity: 0.82,
          fontSize: 22,
          fontWeight: 600,
          letterSpacing: '0.18em',
          textTransform: 'uppercase',
        }}
      >
        {headerTag}
      </div>

      {/* Dual-Color Bottom Subtitles */}
      {activeCaption && (
        <div
          style={{
            position: 'absolute',
            bottom: 54,
            left: '10%',
            right: '10%',
            textAlign: 'center',
            textShadow: '0 2px 12px rgba(0, 0, 0, 0.92)',
          }}
        >
          {activeCaption.type === 'dialogue' && activeCaption.speaker && (
            <div
              style={{
                color: '#D9B382',
                fontSize: 16,
                fontWeight: 700,
                letterSpacing: '0.14em',
                textTransform: 'uppercase',
                marginBottom: 6,
              }}
            >
              {activeCaption.speaker}
            </div>
          )}
          <div
            style={{
              color:
                activeCaption.type === 'dialogue' ? '#F7D98C' : '#FFFFFF',
              fontStyle:
                activeCaption.type === 'dialogue' ? 'italic' : 'normal',
              fontSize: 32,
              fontWeight: 500,
              lineHeight: 1.35,
            }}
          >
            {activeCaption.text}
          </div>
        </div>
      )}
    </AbsoluteFill>
  );
};
```
