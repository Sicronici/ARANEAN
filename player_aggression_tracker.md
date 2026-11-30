
using UnityEngine;
using System.Collections.Generic;

public enum Player_Aggression_Type { Passive, Aggressive }

public class player_aggression_tracker : MonoBehaviour
{
    public static player_aggression_tracker instance;

    [Header("Aggression Thresholds")]
    [SerializeField] private float aggressive_kill_interval = 2.5f;
    [SerializeField] private int min_kills_for_evaluation = 3;
    [SerializeField] private float evaluation_window = 30f;

    private List<float> kill_timestamps = new List<float>();
    private Player_Aggression_Type current_type = Player_Aggression_Type.Passive;
    private float session_start_time;

    public Player_Aggression_Type Current_Type => current_type;
    public float Preferred_Melee_Ratio { get; private set; } = 0.6f;
    public float Preferred_Range_Ratio { get; private set; } = 0.4f;

    private void Awake()
    {
        if (instance == null)
            instance = this;
        else
            Destroy(gameObject);
    }

    private void Start()
    {
        session_start_time = Time.time;
        Recalculate_Preferences();
    }

    public void Register_Kill()
    {
        kill_timestamps.Add(Time.time);
        Evaluate_Aggression();
        Recalculate_Preferences();
    }

    private void Evaluate_Aggression()
    {
        if (kill_timestamps.Count < min_kills_for_evaluation)
        {
            current_type = Player_Aggression_Type.Passive;
            return;
        }

        float window_start = Time.time - evaluation_window;
        List<float> recent_kills = new List<float>();

        foreach (float t in kill_timestamps)
        {
            if (t >= window_start)
                recent_kills.Add(t);
        }

        if (recent_kills.Count < 2)
        {
            current_type = Player_Aggression_Type.Passive;
            return;
        }

        float total_interval = 0f;
        for (int i = 1; i < recent_kills.Count; i++)
            total_interval += recent_kills[i] - recent_kills[i - 1];

        float average_interval = total_interval / (recent_kills.Count - 1);

        current_type = average_interval <= aggressive_kill_interval
            ? Player_Aggression_Type.Aggressive
            : Player_Aggression_Type.Passive;
    }

    private void Recalculate_Preferences()
    {
        if (current_type == Player_Aggression_Type.Aggressive)
        {
            Preferred_Melee_Ratio = 0.3f;
            Preferred_Range_Ratio = 0.7f;
        }
        else
        {
            Preferred_Melee_Ratio = 0.7f;
            Preferred_Range_Ratio = 0.3f;
        }
    }

    public void Reset_Tracker()
    {
        kill_timestamps.Clear();
        current_type = Player_Aggression_Type.Passive;
        session_start_time = Time.time;
        Recalculate_Preferences();
    }
}

